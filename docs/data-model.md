# Dayform: Data Model

All data is stored on the phone in one Room (SQLite) database, currently **schema version 8**. Settings live separately in DataStore.

Conventions:
- **Days** are stored as `epochDay` (days since 1970-01-01, local calendar), so "a day" never depends on time zone or time of day.
- **Moments** are stored as epoch milliseconds (`...Millis`).
- **Soft delete:** habits and tasks have `deletedAtMillis`; a non-null value means "in the Deleted folder". They are removed for good after 30 days.
- **Per-day records** (completions, skips, counts, notes) have a composite primary key `(habitId, epochDay)`, so there is at most one per habit per day.
- Child rows are removed with their parent (`ON DELETE CASCADE`).

## Diagram

```mermaid
erDiagram
    habits ||--o{ habit_completions : "done on"
    habits ||--o{ habit_skips : "skipped on"
    habits ||--o{ habit_counts : "counted on"
    habits ||--o{ habit_day_notes : "noted on"
    habits ||--o{ habit_items : "daily checklist"
    habit_items ||--o{ habit_item_completions : "ticked on"
    tasks ||--o{ checklist_items : "checklist"
    habits |o..o{ tasks : "optional link (no FK)"
    mood_check_ins
```

## Tables

### habits
| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| name | TEXT | |
| icon | TEXT | |
| note | TEXT? | |
| scheduleType | TEXT | `DAILY`, `WEEKDAYS` or `TIMES_PER_WEEK` |
| weekdayMask | INTEGER | One bit per weekday (Monday = bit 0); used by `WEEKDAYS` |
| timesPerWeek | INTEGER | Weekly target; used by `TIMES_PER_WEEK` |
| reminderMinuteOfDay | INTEGER? | Daily reminder time, minutes after midnight |
| createdEpochDay | INTEGER | First active day |
| archivedEpochDay | INTEGER? | First day no longer active |
| deletedAtMillis | INTEGER? | Soft delete |
| sortOrder | INTEGER | The person's own order |
| goalTarget / goalUnit | INTEGER? / TEXT? | Numeric goal, e.g. 8 glasses |
| importance | TEXT? | Category (Health, Money, Work, Family, Learning, Home, Errands, Social, Personal, Creative) |
| importanceByUser | INTEGER (bool) | True once the person picked the category; suggestions never overwrite it |

### habit_completions
| Column | Type | Notes |
|---|---|---|
| habitId, epochDay | PK | One per habit per day; presence = done |
| completedAtMillis | INTEGER | When it was checked off |

### habit_skips, habit_counts, habit_day_notes
Per-day records keyed by `(habitId, epochDay)`:
- **habit_skips:** a deliberately skipped day (counts as not scheduled).
- **habit_counts:** `count` towards the numeric goal that day.
- **habit_day_notes:** a one-line `text` note for that day.

### habit_items, habit_item_completions
A habit's optional daily checklist: `habit_items(id, habitId, text, position)` is the template; `habit_item_completions(itemId, epochDay)` records which items were ticked on which day.

### tasks
| Column | Type | Notes |
|---|---|---|
| id | INTEGER PK | |
| title / notes | TEXT / TEXT? | |
| dueEpochDay | INTEGER? | Due day |
| dueMinuteOfDay | INTEGER? | Optional due time, minutes after midnight |
| remindMinutesBefore | INTEGER? | Reminder offset before the due moment (0 = at the due time) |
| isCompleted / completedAtMillis | INTEGER (bool) / INTEGER? | |
| createdAtMillis | INTEGER | |
| deletedAtMillis | INTEGER? | Soft delete |
| habitId | INTEGER? | Optional link to a habit (no foreign key: a missing habit just means "no link") |
| repeatUnit / repeatEvery | TEXT? / INTEGER | `DAY`, `WEEK` or `MONTH` every N; null = does not repeat |
| importance / importanceByUser | TEXT? / INTEGER (bool) | Category, as for habits |

### checklist_items
`(id, taskId, text, isDone, position)`: a task's ordered checklist.

### mood_check_ins
`(id, epochDay, slot, mood, note, createdAtMillis)`: one check-in (how the person felt). `slot` is `MORNING`, `AFTERNOON` or `EVENING`; `mood` is `FOGGY`, `LOW`, `STEADY`, `UPBEAT` or `RESTLESS` (stored as names, so reordering the enum never changes old rows). A unique index on `(epochDay, slot)` keeps one answer per window per day: saving again replaces it. `note` is optional, trimmed, at most 500 characters. No foreign keys. Rows with an unknown `slot` or `mood` (from a future version) are skipped when read.

Check-in *settings* (pop-up on/off, reminders on/off, each window's switch and time, and the last "Not now") are in DataStore, not in the database.

## Schema history

Every change ships with an explicit migration and is covered by a migration test.

| Version | Change |
|---|---|
| 1 | Habits, habit completions, tasks |
| 2 | Task checklists |
| 3 | Habit daily checklists (items and per-day ticks) |
| 4 | Soft delete (Deleted folder) for habits and tasks |
| 5 | Skipped days, numeric goals, day notes, habit order, task–habit links, repeating tasks |
| 6 | Categories on habits and tasks (meaning-aware ranking) |
| 7 | Due time and reminders on tasks |
| 8 | Mood check-ins (`mood_check_ins`) |

## Backup format

**Not yet included:** check-ins and their settings are not part of export/restore (follow-up). Restoring a backup leaves existing check-ins untouched.

Export writes the whole database as one JSON file (tables as arrays of rows, plus settings and a format version). Restore validates the file (version, duplicate ids, rows pointing at missing parents) before replacing anything. New columns are added as optional fields, so older backups still restore.
