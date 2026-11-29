# Dayform

A calm, local-first Android habit tracker and to-do list, with an on-device AI helper for the moment you don't know where to start.

This repository documents how Dayform is designed. The source code is private.

## What Dayform does

- **Habits** on daily, weekday or N-times-a-week schedules, with check-offs, count-up goals ("8 glasses"), daily checklists, notes, skips and reminders.
- **"Showed up" instead of streaks.** A day counts when you did at least one habit; a missed day resets nothing.
- **Tasks** with due days and times, reminders, checklists, repeats, links to habits and categories. Ticking the last step completes the task.
- **Prioritize:** ranks open tasks and today's habits by urgency and meaning, so a daily medicine comes before overdue taxes.
- **Help me plan:** an on-device AI (Gemma 4 E2B via LiteRT-LM) that turns a task into small, concrete actions, sized to the task and to the time you have. **Stuck?** replaces just the step you're stuck on.
- **Private by design:** no account, no cloud, no analytics. The only network use is the optional one-time model download (about 2.6 GB); after that everything works offline.

## Documents

| Document | What it covers |
|---|---|
| [Architecture](docs/architecture.md) | Layers, data flow, on-device AI design, privacy, testing |
| [Data model](docs/data-model.md) | Database tables, relationships, schema history, backup format |
| [Behavior spec](docs/behavior-spec.md) | Schedules, "showed up", tasks, reminders, Prioritize scoring, task breakdown rules |
| [Design spec](docs/design-spec.md) | The "Quiet luxury" look and feel: color, type, shapes, components, screens, copy tone |
| [Growth plant](docs/growth-plant.md) | The living plant on Progress: philosophy (a journey, not achievements), how it grows, the first flower, look and interaction |

## Built with

Kotlin · Jetpack Compose · Hilt · Room · DataStore · Navigation Compose · LiteRT-LM (Gemma 4 E2B)
