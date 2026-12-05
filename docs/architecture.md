# Dayform: Architecture

Dayform is a single-module Android app (Kotlin, Jetpack Compose) for habits and to-dos, designed with people with ADHD in mind, with an on-device AI helper for breaking tasks down. It is local-first: no account, no server, no analytics. All data lives in a Room database on the phone.

## At a glance

| | |
|---|---|
| Platform | Android, minSdk 26, targetSdk 36 |
| Language / UI | Kotlin 2.0, Jetpack Compose (Material 3, re-themed) |
| Pattern | MVVM with unidirectional data flow: Compose screen → ViewModel (StateFlow of UI state) → repository → Room |
| Dependency injection | Hilt |
| Persistence | Room (SQLite), schema version 10; DataStore for settings and the app's own use |
| Navigation | Navigation Compose with type-safe (serializable) routes; the four main tabs share one pager |
| Background work | AlarmManager + broadcast receivers for reminders; app-scoped coroutines for day-start work; no background service |
| On-device AI | LiteRT-LM running Gemma 4 E2B on the CPU; model downloaded once on request |
| Network | Only the optional one-time model download (through the system DownloadManager), pinned to one version and checked by SHA-256 |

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

- **UI layer (`feature/*`).** One folder per screen or sheet: Today, Habits, Tasks, Progress, Simplify and Focus (`breakdown`), quick add, first run, Welcome back (`freshstart`), check-ins and feelings, Notifications, Settings, Deleted. Each screen has a ViewModel that exposes one immutable UI state as a `StateFlow` and takes user actions as plain function calls. Screens are stateless about data; they only render state and send events.
- **Design system (`core/designsystem`, `core/ui`).** Colors, type and shapes are tokens; screens never hard-code a color or font size. Shared components (checks, chips, fields, rows, dialogs, the time picker) are reused across screens. See [design-spec.md](design-spec.md).
- **Domain logic (`core/domain`).** Pure functions with no Android dependencies: schedules ("is this habit due today?"), "showed up" counts, task lists (today, older, no date), repeat rules, reminder timing, weekly summaries, the Welcome back and first-run rules, what a folded task row shows, quick add, notification status. Fully unit-tested. Any rule that filters, counts or decides what the person is told lives here or in a UI-state property, never in a screen. See [behavior-spec.md](behavior-spec.md).
- **Data layer (`core/data`).** Repository interfaces with offline implementations over Room and DataStore. Repositories expose `Flow`s, so every screen updates live when data changes. Backup export/restore is a repository too (JSON file chosen through the system file picker).
- **Database (`core/database`).** Room entities, DAOs and explicit migrations for every schema change. See [data-model.md](data-model.md).
- **Reminders (`core/reminders`).** Habit reminders, task reminders, check-in reminders and the weekly summary. A coordinator observes the database and settings and keeps one alarm per item in step with edits, completions and deletions; a boot receiver re-arms alarms after a reboot, app update or time change. Task reminders use exact alarms when Android allows them, and a receiver never silently drops an alarm that fires a little early (it notifies within a tolerance or sets it again). The Notifications page reads the real permission state each time it is shown.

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

## Time and the app's day

- **One clock.** Everything that needs "now" or "today" gets an injected `Clock` whose time zone is read from the phone on every use, and observes `todayFlow`, which emits the date again at midnight and whenever the phone's date, time or zone changes. Screens never read the system clock themselves.
- **Day-start work** runs in app-scoped singletons started with the app: open repeating tasks left behind move forward to this period's day, in one database transaction.
- **Opening the app.** Sheets that may open when the app comes to the front are hosted at the top of the app, one at a time: the first run (which stands in for the whole app until it is done or skipped), then Welcome back, then the check-in pop-up. Anything decided "for today" keeps the day it was decided on, so a late time-change broadcast cannot empty a sheet under the person.

## On-device AI

The two helpers live only on Tasks (never on Today): **Focus** ranks what to do first, and **Simplify** turns a task into small actions. Only Simplify uses the model.

```mermaid
flowchart LR
    Q["Fixed questions<br/>(time, progress, blocker)"] --> C["Size + optional<br/>follow-up question"]
    C -->|quick / medium| A["Actions"]
    C -->|large| P["Stages"] --> A
    A --> E["Person edits, shrinks,<br/>asks for a change, saves"]
    Q -.->|no model on the phone| S["Starter plan<br/>(templates, no model)"] --> E
```

- **Model.** Gemma 4 E2B (Apache 2.0) in LiteRT-LM format, about 2.6 GB, downloaded once when the person asks (from Simplify, the first run or Settings). The download is pinned to one published revision and checked by size and SHA-256 before it is used; a file that does not match is deleted. It is stored in the app's own storage, works offline afterwards, and can be deleted from Settings. Phones without a 64-bit ARM CPU or with too little memory are told before any download and are never asked again.
- **Small, focused calls.** Instead of one large prompt, the planner makes a few small calls (size the task and maybe ask one follow-up, plan stages for large tasks, turn a stage into actions, replace one step the person is stuck on). This suits a 2B-parameter model. The person waits once: the follow-up check runs quietly on the questions page and only the plan gets a "Thinking" screen.
- **Structured output.** Every reply is forced into a JSON schema by constrained decoding and then validated; unreadable replies are retried once.
- **The app supplies context, the model writes.** The person's answers (time available, progress, what is in the way) are turned into explicit instructions by the app, so the model does not have to infer the person's situation. What fits in the time available is the app's own arithmetic, not the model's.
- **Never a blank page.** Without the model (not downloaded, not supported, or failed), Simplify builds a starter plan from a small set of templates shaped by the same answers, in plain Kotlin with tests. On phones with the model, an optional quick draft shows such a plan while the model thinks.
- **The person stays in control.** Suggestions are always editable; edited steps survive a rewrite word for word; nothing changes a task until the person saves or accepts. An unfinished plan is kept and offered again, never applied silently.
- **Memory.** The engine is released three minutes after its last call, or sooner when Android asks for memory, and reloaded on the next request.
- **Focus is not AI.** Ranking open tasks and today's habits is deterministic arithmetic over due dates, open steps and category, so it is instant, explainable and testable. Today's "Focus on X first." uses the same ranking.
- **Isolation.** Every call into the LiteRT-LM library is in one engine class behind an interface; the rest of the app (and the tests) talks to the interface, so the library can be upgraded or swapped in one place.

## Privacy by design

- No account, no cloud sync, no analytics or crash reporting.
- The only network use is the model download the person starts themselves.
- Backups are files the person exports and keeps; nothing is uploaded. The Android system backup is turned off.
- Deleted items stay in a Deleted folder for 30 days, then are removed for good.

## Check-ins (how you've felt)

Data: `MoodCheckInEntity` / `MoodDao` / `MoodRepository` (`OfflineMoodRepository`); settings in DataStore through `AppSettings.checkIns`. Rules are pure functions in `core/domain/MoodCheckIns.kt` (`CheckInPrompts`, `MoodInsights`, `CheckInPlanner`) so they are unit tested without Android. Reminders follow the weekly-summary pattern: `CheckInScheduler` (one inexact alarm per window), `CheckInReceiver`, a separate low-importance notification channel, and `ReminderCoordinator` keeping alarms in step with settings. The pop-up is `CheckInPromptViewModel` + `CheckInSheet`, hosted in `DayformApp` and evaluated on `ON_START` while on the home screen. Screens: `feature/checkin` (sheet, page, Today card, the reminder times shared with the Notifications page) and `feature/mood` (board, Progress card). The pop-up starts off on new installs; a one-time DataStore migration keeps it on for installs from before that change, and the Today card offers it once after the third check-in. Check-ins and their settings are part of the backup.

## Testing

- **Unit tests (JVM):** domain rules, ranking, category suggestions, reminder timing, starter plans, the model file check, AI prompts, schemas and parsers (with a scripted fake engine, so no model is needed). They run on every push in GitHub Actions.
- **Instrumented tests:** every Room migration against exported schemas (and the whole chain from version 1), soft delete and purge, checklist headings, repeat roll-forward, and the backup round trip.
