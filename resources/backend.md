# Back-end Development Guidelines

## Personal Style Reminders

This file contains personal style preferences and reminders for back-end development. Add items as needed.

---

_Add your style preferences here as you discover them during development._

## Mock Data Management

- **Consolidate mock data** in dedicated namespace sections (e.g., `wg_insights.constituent_append`)
- **Mark clearly** with comments: `;; MOCK DATA - Remove when backend ready`
- **Prefix functions** with `mock-` for easy identification
- **Group logically** for easy removal when backend implementation is ready

## Domain Constants

### Confidence Score Thresholds
```clojure
(def confidence-thresholds
  {:fair 50
   :good 80})
```

- **Fair**: 0-50
- **Good**: 51-80
- **Excellent**: 81-100
