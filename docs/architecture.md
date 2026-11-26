# Dayform: Architecture

Dayform is a single-module Android app (Kotlin, Jetpack Compose) for habits and to-dos, with an on-device AI helper for breaking tasks down. It is local-first: no account, no server, no analytics. All data lives in a Room database on the phone.

## At a glance

| | |
|---|---|
| Platform | Android, minSdk 26 |
| Language / UI | Kotlin 2.0, Jetpack Compose (Material 3, re-themed) |
| Pattern | MVVM with unidirectional data flow: Compose screen → ViewModel (StateFlow of UI state) → repository → Room |
| Dependency injection | Hilt |
| Persistence | Room (SQLite), schema version 7; DataStore for settings |
| Navigation | Navigation Compose with type-safe (serializable) routes; the four main tabs share one pager |
| Background work | AlarmManager + broadcast receivers for reminders; no background service |
| On-device AI | LiteRT-LM running Gemma 4 E2B on the CPU; model downloaded once on request |
| Network | Only the optional one-time model download (through the system DownloadManager) |

## Layers

```mermaid
flowchart TD
    UI["UI layer<br/>Compose screens + ViewModels<br/>(feature/*)"]
    DS["Design system<br/>tokens + shared components<br/>(core/designsystem, core/ui)"]
    DOM["Domain logic<br/>pure Kotlin rules<br/>(core/domain)"]
    AI["AI layer<br/>planner, ranker, prompts, parsers<br/>(core/ai)"]
    RT["AI runtime<br/>model download, device check,<br/>LiteRT-LM engine (core/ai/runtime)"]
    DATA["Data layer<br/>repositories (core/data)"]
    DB[("Room database<br/>(core/database)")]
    PREF[("DataStore<br/>settings")]
    REM["Reminders<br/>AlarmManager + receivers<br/>(core/reminders)"]

    UI --> DS
    UI --> DATA
    UI --> DOM
    UI --> AI
    AI --> RT
    AI --> DOM
    DATA --> DB
    DATA --> PREF
    DATA --> DOM
    REM --> DATA
    REM --> DOM
```

- **UI layer (`feature/*`).** One folder per screen: Today, Habits, Tasks, Progress, Break it down / Prioritize, Settings, Deleted. Each screen has a ViewModel that exposes one immutable UI state as a `StateFlow` and takes user actions as plain function calls. Screens are stateless about data; they only render state and send events.
- **Design system (`core/designsystem`, `core/ui`).** Colors, type and shapes are tokens; screens never hard-code a color or font size. Shared components (checks, chips, fields, rows, dialogs, the time picker) are reused across screens. See [design-spec.md](design-spec.md).
- **Domain logic (`core/domain`).** Pure functions with no Android dependencies: schedules ("is this habit due today?"), "showed up" counts, repeat rules, reminder timing, weekly summaries, trends, deleted-item retention. Fully unit-tested. See [behavior-spec.md](behavior-spec.md).
- **Data layer (`core/data`).** Repository interfaces with offline implementations over Room and DataStore. Repositories expose `Flow`s, so every screen updates live when data changes. Backup export/restore is a repository too (JSON file chosen through the system file picker).
- **Database (`core/database`).** Room entities, DAOs and explicit migrations for every schema change. See [data-model.md](data-model.md).
- **Reminders (`core/reminders`).** Habit reminders, task reminders and the weekly summary. A coordinator observes the database and keeps one alarm per item in step with edits, completions and deletions; a boot receiver re-arms alarms after a reboot, app update or time change.

## Data flow

```mermaid
sequenceDiagram
    participant S as Screen (Compose)
    participant VM as ViewModel
    participant R as Repository
    participant DB as Room
    S->>VM: event (e.g. check off a habit)
    VM->>R: suspend call
    R->>DB: write
    DB-->>R: Flow emits new rows
    R-->>VM: mapped domain models
    VM-->>S: new UI state (StateFlow)
```

The database is the single source of truth. Writes never update the UI directly; the UI changes because the observed data changed. This keeps every screen consistent, including after a backup restore or an undo.

## On-device AI

AI features live only inside the Tasks area (never on Today) and run entirely on the phone.

```mermaid
flowchart LR
    Q["Fixed questions<br/>(time, progress, blocker)"] --> C["Size + optional<br/>follow-up question"]
    C -->|quick / medium| A["Actions"]
    C -->|large| P["Stages"] --> A
    A --> E["Person edits, shrinks,<br/>asks for a change, saves"]
```

- **Model.** Gemma 4 E2B (Apache 2.0) in LiteRT-LM format, about 2.6 GB, downloaded once when the person turns the feature on. It is stored in the app's own storage, works offline afterwards, and can be deleted from Settings. Phones without a 64-bit ARM CPU or with too little memory are told before any download.
- **Small, focused calls.** Instead of one large prompt, the planner makes a few small calls (size the task, plan stages for large tasks, turn a stage into actions, replace one step the person is stuck on). This suits a 2B-parameter model.
- **Structured output.** Every reply is forced into a JSON schema by constrained decoding and then validated; unreadable replies are retried once.
- **The app supplies context, the model writes.** The person's answers (time available, progress, what is in the way) are turned into explicit instructions by the app, so the model does not have to infer the person's situation.
- **The person stays in control.** Suggestions are always editable; edited steps survive a rewrite word for word; nothing changes a task until the person saves or accepts.
- **Prioritize is not AI.** Ranking open tasks and today's habits is deterministic arithmetic over due dates, checklist size and category, so it is instant, explainable and testable.
- **Isolation.** Every call into the LiteRT-LM library is in one engine class behind an interface; the rest of the app (and the tests) talks to the interface, so the library can be upgraded or swapped in one place.

## Privacy by design

- No account, no cloud sync, no analytics or crash reporting.
- The only network use is the model download the person starts themselves.
- Backups are files the person exports and keeps; nothing is uploaded.
- Deleted items stay in a Deleted folder for 30 days, then are removed for good.

## Check-ins (how you've felt)

Data: `MoodCheckInEntity` / `MoodDao` / `MoodRepository` (`OfflineMoodRepository`); settings in DataStore through `AppSettings.checkIns`. Rules are pure functions in `core/domain/MoodCheckIns.kt` (`CheckInPrompts`, `MoodInsights`, `CheckInPlanner`) so they are unit tested without Android. Reminders follow the weekly-summary pattern: `CheckInScheduler` (one inexact alarm per window), `CheckInReceiver`, a separate low-importance notification channel, and `ReminderCoordinator` keeping alarms in step with settings. The pop-up is `CheckInPromptViewModel` + `CheckInSheet`, hosted in `DayformApp` and evaluated on `ON_START` while on the home screen. Screens: `feature/checkin` (sheet, page, settings, Today card) and `feature/mood` (board, Progress card).

## Testing

- **Unit tests (JVM):** domain rules, ranking, category suggestions, reminder timing, AI prompts, schemas and parsers (with a scripted fake engine, so no model is needed).
- **Instrumented tests:** every Room migration against exported schemas, soft delete and purge, and the backup round trip.
