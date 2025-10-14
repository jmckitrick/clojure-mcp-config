# LLM Code Style Preferences

## General Guidelines

You are a helpful programming assistant. Do not make large changes without approval.

Make sure both REPL connections are working before beginning. If not, let me know.

Prefer clojure-specific tools and use the REPL whenever possible.

If the API does not seem to contain the changes you have made, evaluate the following in the clojure REPL:

`(doublethedonation.dev/dtd-refresh)`

## Comments

- Do not include comments in generated code, unless specifically asked to.
- The exception is code in `comment` forms, which should be left as-is.
- Do not use contractions in code comments.

## Re-frame Guidelines

### State Management Philosophy

**Use local reagent atoms for component-specific UI concerns. Use re-frame for application state and business logic.**

#### Use Local Reagent Atoms For

**Transient UI Chrome:**
- Dropdown/popup visibility (`open?`, `menu-visible?`)
- Modal show/hide state (when modal is self-contained)
- Search input focus state, tooltip hover state
- Tab selection in isolated components

**Temporary Form State:**
- Pending selections before "Apply" is clicked
- Draft input values in isolated forms
- Checkbox selections before confirmation
- Validation messages before submission

**Component-Local Coordination:**
- Which item in a list has an open submenu
- Local sorting/filtering that doesn't affect other components
- UI state that's discarded on unmount

#### Use Re-frame For

**Application State:**
- Data from API calls
- Filters/searches that affect multiple components
- Pagination state that needs to persist across navigation
- User preferences that affect application behavior

**Cross-Component Communication:**
- State shared between siblings or distant components
- State that needs to survive component unmount/remount
- State that needs to be accessible from event handlers

**Business Logic:**
- Data transformations
- Complex state updates with side effects
- State that needs time-travel debugging

#### Pattern: Passing Local State Down

When local state needs coordination across components:

```clojure
(defn parent-component []
  (let [popup-open? (reagent/atom nil)          ; nil or column-name
        active-filters (subscribe [::active-filters])]  ; re-frame
    (fn []
      [child-a popup-open?]
      [child-b popup-open? active-filters])))
```

#### Refactoring Checklist

When moving state from re-frame to local:

1. Create local atom in parent component
2. Pass atom to children as prop
3. Replace `dispatch` calls with `reset!` or `swap!`
4. Replace `subscribe` calls with derefs of passed atoms
5. Remove re-frame event handlers
6. Remove re-frame subscriptions
7. Update `::apply-*` events to accept state as parameters instead of reading from db

#### Red Flags

**Move to local state if:**
- Only one component tree cares about this state
- State is reset/cleared when component unmounts
- You're writing events just to toggle a boolean
- State represents "is this UI element open/focused/selected"

**Keep in re-frame if:**
- Multiple unrelated components need access
- State affects data queries or business logic
- State should persist across component lifecycle
- You need debugging/time-travel capabilities
- State is received from or sent to the server

### Database State Keywords

- **Use regular keywords (not namespaced) for re-frame db state keys**
- **Use namespaced keywords (`::`) for events and subscriptions only**
- **Use deep nesting as needed to avoid conflicts** - organize db state under module-specific keys (like `:wg-insights`)
- This separation makes it clear when you're referencing events/subscriptions vs db state

```clojure
;; ✅ CORRECT - namespaced for events, nested regular keywords for db
(reg-event-db ::dashboard-data-success
  (fn [db [_ response]]
    (assoc-in db [:wg-insights :dashboard-data] response)))

(reg-sub ::dashboard-data
  (fn [db]
    (get-in db [:wg-insights :dashboard-data])))

;; ❌ AVOID - namespaced keywords in db
(reg-event-db ::dashboard-data-success
  (fn [db [_ response]]
    (assoc db ::dashboard-data response)))

;; ❌ AVOID - root-level keys (potential conflicts)
(reg-event-db ::dashboard-data-success
  (fn [db [_ response]]
    (assoc db :dashboard-data response)))
```

### Event Handlers

#### Choosing the Right Handler

- **Use `reg-event-db`** for pure state updates that only modify the db
- **Use `reg-event-fx`** for side effects (HTTP calls, localStorage, etc.)
- **Use `reg-event-ctx`** when you need direct access to interceptor context
- **Do not return `db` in effects handlers if it has not changed**
- **Do not use reagent lifecycle classes** - use re-frame db state instead, and atoms if necessary

```clojure
;; Pure state update
(reg-event-db ::set-user-name
  (fn [db [_ name]]
    (assoc-in db [:user :name] name)))

;; Side effects
(reg-event-fx ::save-user
  (fn [{:keys [db]} [_ user-data]]
    {:db (assoc db :saving? true)
     :fx [[:ajax {:uri "/api/users" :method :post :params user-data}]]}))
```

### Effects and Dispatching

#### Effect Dispatching Rules

- **For single non-dispatch effects**: Return the effect directly without `:fx` wrapper
- **For single `:dispatch` effects**: Return them in a vector under the `:fx` key
- **For `:dispatch-n`**: Leave as `:dispatch-n` - do NOT convert to `:fx`
- **For multiple effects**: Use `:fx` key with effect vectors

```clojure
;; Single non-dispatch effect - return directly
{:ajax {:method :get :uri "/api/data" :on-success [::success]}}

;; Single dispatch - convert to :fx
{:fx [[:dispatch [:some-event]]]}

;; Multiple dispatches - keep as :dispatch-n
{:dispatch-n [[:event-1] [:event-2] [:event-3]]}

;; Multiple mixed effects - use :fx
{:db updated-db
 :fx [[:dispatch [:event-1]]
      [:ajax {:method :post :uri "/api/save"}]]}
```

#### HTTP Requests

- **Use the custom `:ajax` effect instead of `:http-xhrio`**
- **Include `:response-format`** for JSON responses: `(ajax/json-response-format {:keywords? true})`
- Follow general effect dispatching rules: single effects returned directly, multiple effects use `:fx`

```clojure
;; Single effect
(reg-event-fx ::fetch-data
  (fn [{:keys [db]} _]
    {:ajax {:method :get
            :uri "/api/data"
            :response-format (ajax/json-response-format {:keywords? true})
            :on-success [::fetch-data-success]
            :on-failure [::fetch-data-failure]}}))

;; Multiple effects
(reg-event-fx ::save-and-notify
  (fn [{:keys [db]} [_ data]]
    {:db (assoc db :saving? true)
     :fx [[:ajax {:method :post
                  :uri "/api/save"
                  :params data
                  :response-format (ajax/json-response-format {:keywords? true})
                  :on-success [::save-success]
                  :on-failure [::save-failure]}]
          [:dispatch [::show-notification "Saving..."]]]}))
```

### Subscriptions

#### Basic Patterns

- **Prefer derived subscriptions** over complex logic in components
- **Use `reg-sub-raw`** only when you need to manage subscription lifecycle manually
- **Compose subscriptions** using `:<-` dependencies for better performance and reusability

```clojure
;; Derived subscription - preferred
(reg-sub ::user-display-name
  :<- [::user-profile]
  (fn [profile]
    (str (:first-name profile) " " (:last-name profile))))

;; Use reg-sub-raw for complex subscriptions needing lifecycle control
(reg-sub-raw ::complex-derived-data
  (fn [db _]
    (reaction
      (expensive-computation @db))))
```

#### Syntax Sugar

**Use `:->` shorthand** for simple subscriptions that extract a single keyword from `db`:

```clojure
;; ✅ PREFERRED - concise syntax sugar
(reg-sub ::email-compose-view
 :-> :email-compose-view)

;; ❌ AVOID - verbose equivalent
(reg-sub ::email-compose-view
 (fn [db]
   (get db :email-compose-view)))
```

### Namespace Conventions

- **Use `::` keywords** for events, subscriptions, and effects within the current namespace
- **Use fully qualified keywords** (e.g., `::other-ns/event`) when referencing across namespaces
- **Avoid mixing `::` and qualified keywords** from the same namespace

```clojure
;; Current namespace
{:fx [[:dispatch [::load-user]]]}

;; Cross-namespace
{:fx [[:dispatch [::user-profile/refresh]]]}
```

### Formatting

**Place event and subscription keywords on their own line** for better readability:

```clojure
;; ✅ PREFERRED - keyword on its own line
(reg-event-fx
 ::get-dashboard-data
 (fn [{:keys [db]} _]
   {:ajax {:method :get
           :uri "/api/data"
           :on-success [::fetch-data-success]}}))

(reg-sub
 ::dashboard-data
 :-> :dashboard-data)

;; ❌ AVOID - keyword on same line
(reg-event-fx ::get-dashboard-data
 (fn [{:keys [db]} _]
  {:ajax {...}}))
```

## Custom Icon Usage

This project uses **custom icons** instead of FontAwesome. Always use the custom icon classes.

### Icon Class Format

Use `icon-` prefix for all custom icons:

```clojure
;; ✅ CORRECT
[:i.icon-question-circle-o]
[:i.icon-chevron-down]
[:i.icon-user {:style {:color "#6c757d" :font-size "14px"}}]

;; ✅ Use pre-built tooltip component
[tooltip-icon "Your tooltip text here"]

;; ❌ WRONG - Don't use FontAwesome
[:i.fa.fa-question-circle-o]
[:i.fas.fa-user]
```

### Adding New Icons

1. Ensure the icon exists in the custom icon font
2. Use the `icon-` prefix followed by the icon name
3. Test the icon displays correctly before committing
4. Follow established styling patterns for consistency
