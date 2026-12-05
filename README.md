# Dayform

A calm, local-first Android habit tracker and to-do list, designed with people with ADHD in mind, with an on-device AI helper for the moment you don't know where to start.

This repository documents how Dayform is designed. The source code is private.

## What Dayform does

- **Habits** on daily, weekday or N-times-a-week schedules, with check-offs, count-up goals ("8 glasses"), daily checklists, notes, skips and reminders.
- **"Showed up" instead of streaks.** A day counts when you did a habit or finished a task; a missed day resets nothing and is never shown as a failure.
- **Tasks** with quick add, due days and times, reminders, checklists, repeats, links to habits and categories. A task shows only its next step; ticking the last step completes it. Tasks from earlier days are "older", in plain words, never "overdue", and stay out of today's count.
- **Welcome back:** after a few days away, one calm sheet sorts what was waiting (today, next week, or let go).
- **Focus:** ranks open tasks and today's habits by urgency and meaning, so a daily medicine comes before late taxes. No AI, just clear arithmetic.
- **Simplify:** an on-device AI (Gemma 4 E2B via LiteRT-LM) that turns a task into small, concrete actions, sized to the task and to the time you have. Without the model it still gives a starter plan at once. **Stuck?** replaces just the step you're stuck on.
- **Check-ins:** how you've felt, three moments a day, kept only on your phone.
- **A growth plant** on Progress that grows one leaf for each day you showed up, and never wilts.
- **Private by design:** no account, no cloud, no analytics. The only network use is the optional one-time model download (about 2.6 GB, pinned and checked); after that everything works offline.

## Documents

| Document | What it covers |
|---|---|
| [Architecture](docs/architecture.md) | Layers, data flow, time and the app's day, on-device AI design, privacy, testing |
| [Data model](docs/data-model.md) | Database tables, relationships, schema history, settings, backup format |
| [Behavior spec](docs/behavior-spec.md) | Schedules, "showed up", Today, tasks, Welcome back, first run, reminders, check-ins, Focus scoring, Simplify rules |
| [Design spec](docs/design-spec.md) | The "Quiet luxury" look and feel: color, type, shapes, components, screens, copy tone |
| [Growth plant](docs/growth-plant.md) | The living plant on Progress: philosophy (a journey, not achievements), how it grows, the first flower, look and interaction |

## Built with

Kotlin · Jetpack Compose · Hilt · Room · DataStore · Navigation Compose · LiteRT-LM (Gemma 4 E2B)
