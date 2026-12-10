# Data Model

<!-- sdlc:auto:start entities -->
### settings

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| daily_goal | number | False | null | False |
| unit | string (ml\|oz\|glasses) | False | null | False |
| reminders_enabled | boolean | False | null | False |
| reminder_interval_minutes | number | False | null | False |
| active_hours_start | number (0-23) | False | null | False |
| active_hours_end | number (0-23) | False | null | False |

### drink_entry

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | string (uuid) | True | null | False |
| day | string (YYYY-MM-DD, device local) | False | null | False |
| amount | number (stored in ml, displayed per unit) | False | null | False |
| preset | string (glass\|bottle\|custom) | False | null | False |
| logged_at | number (epoch ms) | False | null | False |

### day_summary

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| day | string (YYYY-MM-DD) | True | null | False |
| total_amount | number (ml) | False | null | False |
| goal_at_day | number | False | null | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| day_summary | drink_entry | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  settings {
    number daily_goal FK
    string__ml_oz_glasses_ unit FK
    boolean reminders_enabled FK
    number reminder_interval_minutes FK
    number__0_23_ active_hours_start FK
    number__0_23_ active_hours_end FK
  }
  drink_entry {
    string__uuid_ id PK,FK
    string__YYYY_MM_DD__device_local_ day FK
    number__stored_in_ml__displayed_per_unit_ amount FK
    string__glass_bottle_custom_ preset FK
    number__epoch_ms_ logged_at FK
  }
  day_summary {
    string__YYYY_MM_DD_ day PK,FK
    number__ml_ total_amount FK
    number goal_at_day FK
  }
  day_summary ||--o{ drink_entry : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
