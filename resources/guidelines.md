# LLM Code Style Preferences

## Clojure Style Guidelines

### Comments
- Do not include comments in generated code, unless specifically asked to.
- The exception is code in `comment` forms, which should be left as-is

### re-frame Guidelines

#### General
- Do not use reagent lifecyle classes - use re-frame db state instead, and atoms if necessary

#### Database State Management
- Do not return `db` in effects handlers if it has not changed

#### Effect Dispatching
- **For single `:dispatch` effects**: Return them in a vector under the `:fx` key
- **For `:dispatch-n`**: Leave as `:dispatch-n` - do NOT convert to `:fx`
- **For other effects mixed with dispatches**: Use `:fx` key with dispatch vectors

Examples:
```clojure
;; Single dispatch - convert to :fx
{:fx [[:dispatch [:some-event]]]}

;; Multiple dispatches - keep as :dispatch-n
{:dispatch-n [[:event-1] [:event-2] [:event-3]]}

;; Mixed effects - use :fx
{:db updated-db
 :fx [[:dispatch [:event-1]]
      [:http-xhrio {...}]]}
```

#### Event Handler Patterns
- **Use `reg-event-db`** for pure state updates that only modify the db
- **Use `reg-event-fx`** for side effects (HTTP calls, localStorage, etc.)
- **Use `reg-event-ctx`** when you need direct access to interceptor context

Examples:
```clojure
;; Pure state update
(reg-event-db ::set-user-name
  (fn [db [_ name]]
    (assoc-in db [:user :name] name)))

;; Side effects
(reg-event-fx ::save-user
  (fn [{:keys [db]} [_ user-data]]
    {:db (assoc db :saving? true)
     :fx [[:http-xhrio {:uri "/api/users" :method :post :params user-data}]]}))
```

#### Subscription Patterns
- **Prefer derived subscriptions** over complex logic in components
- **Use `reg-sub-raw`** only when you need to manage subscription lifecycle manually
- **Compose subscriptions** using `:<-` dependencies for better performance and reusability

Examples:
```clojure
;; Derived subscription - preferred
(reg-sub ::user-display-name
  :<- [::user-profile]
  (fn [profile]
    (str (:first-name profile) " " (:last-name profile))))

;; Use reg-sub-raw for complex subscriptions that need lifecycle control
(reg-sub-raw ::complex-derived-data
  (fn [db _]
    (reaction
      (expensive-computation @db))))
```

#### Namespace Conventions
- **Use `::` keywords** for events, subscriptions, and effects within the current namespace
- **Use fully qualified keywords** (e.g., `::other-ns/event`) when referencing across namespaces
- **Avoid mixing `::` and qualified keywords** from the same namespace

Examples:
```clojure
;; Current namespace
{:fx [[:dispatch [::load-user]]]}

;; Cross-namespace
{:fx [[:dispatch [::user-profile/refresh]]]}
```

#### Keywords
- Use regular keywords to access `db` (e.g., `:user-data`, `:loading`)
- Use namespaced keywords for re-frame subscriptions, events and effects (e.g., `::load-user`, `::user-profile`)
