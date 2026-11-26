# Dayform: Behavior Spec

The rules behind what Dayform shows. They are implemented as pure functions and covered by unit tests.

## Days and weeks
- A **day** is a local calendar date; it rolls over at local midnight.
- A **week** is 7 days starting on the person's week-start setting (Monday by default).
- A habit is **active** on a day from its creation day until the day before it was archived.

## Habits

### Schedules
| Schedule | Scheduled on a day when |
|---|---|
| Every day | the habit is active |
| Chosen weekdays | the habit is active and the weekday is chosen |
| N times a week (1–7) | the habit is active; any day counts towards the weekly target |

A **skipped** day counts as not scheduled: it is never a miss.

### Due today
- Every day / chosen weekdays: due when scheduled.
- N times a week: due until the weekly target is met. A habit already done today stays visible so it can be unchecked.

### Done
- **Check off:** done when checked.
- **Count up** (numeric goal, e.g. 8 glasses): done when the day's count reaches the target.
- **Daily checklist:** done when every item is ticked that day; partly ticked days earn a share (1 of 4 = 25%) in progress views.

### "Showed up" instead of streaks
- A day counts as **showed up** when at least one due habit was done.
- Missing a day resets nothing and is never shown as a failure. Progress reads "3 of 4 days you showed up", not "streak broken".
- A habit's weekly target is how many times it is scheduled in the current week (or N for N-times-a-week habits).

## Tasks
- **Due:** optional day, optional time on that day. Overdue is shown plainly with the date ("Overdue since Nov 11"), never in red.
- **Ordering:** by due day, then due time, then creation.
- **Checklists:** ticking the last open step completes the task; unticking a step on a completed task reopens it.
- **Repeating tasks:** completing one moves it to its next due day instead of closing it. The next day is the first repeat step after the old due day that is later than today, so a task done late never comes back already overdue. Monthly repeats keep their day of the month (the 31st becomes the 30th in short months, then the 31st again).
- **Categories:** suggested from the title as the person types; the person's own choice is never overwritten.

## Reminders
- **Habit reminder:** a daily time; it only notifies if the habit is still open that day.
- **Task reminder:** at the due time, 10 minutes, 1 hour or 1 day before. A task with a due day but no time is anchored to 9:00 am on that day. Completing or deleting the task cancels it; a repeating task re-arms for its next due day.
- Alarms are set again after a reboot, an app update or a time-zone change.
- **Weekly summary (optional):** Sunday evening, a short note on the week.

## Prioritize ("What first?")
Ranks open tasks and today's unfinished habits. Deterministic: no AI involved.

`score = urgency (from the date) + category weight`

- **Category weights:** Health 40, Money 25, Work 20, Family 15, Learning 12, Home 10, unset 10, Errands 8, Social 6, Personal 5, Creative 5.
- **Urgency:**
  - overdue: 70, plus 2 per day late, capped at 10 days;
  - due today, or a habit due today: 70;
  - due later: 60 minus 8 per day left, never below 20;
  - plus 15 ("start now") when the open checklist will not fit if started later (6 steps a day);
  - no date: 5, plus 1 per 4 days of age (capped at 28 days).
- **Essentials:** Health items due today or late are pinned above everything else. A daily medicine always comes before overdue taxes; overdue taxes still come before ordinary things due today.

## Task breakdown (on-device AI)
1. The person describes the task (or picks one) and answers fixed questions: time available now, progress, what is in the way.
2. The model sizes the task and may ask one follow-up question with real answer options (answer by tapping an option, typing, or skipping). Questions with placeholder options ("Option A") are dropped.
3. **Quick** tasks with nothing in the way are kept whole: one action, the task itself (the size can be changed to ask for a breakdown). With a blocker, quick tasks get 1–2 actions; **medium** 3–5, **large** tasks get 2–5 stages first, then up to 7 actions for the next coherent chunk (never an exhaustive project plan). These are limits, not quotas.
4. **First action:** chosen from the actual task, its stage and the person's progress: the smallest action that produces meaningful progress or removes an immediate obstacle (not the smallest possible action). About 2 minutes when that is natural, never a trivial or unrelated action to fit the time. Preparation is not progress: no default "open the app/file" step unless it is a genuine prerequisite. A thinking or deciding action leaves something visible.
5. **Order:** logical dependencies first; among the actions that can come next, the one needing the least effort or building the most momentum. Work with a natural order (reading, writing) starts with the next part in that order. Listing options is followed by choosing one, and a stage's actions together achieve that stage.
6. **No assumptions:** no specific people, tools or information the person has not mentioned; reasonable, tool-neutral actions instead.
7. The person's situation steers the plan: not knowing where to start → a meaningful entry point; overwhelmed → a smaller first scope, same goal; already started → continue, do not restart.
8. Everything is editable. Edited steps survive a rewrite; removed steps do not come back.
9. **Stuck?** on the next open step of a saved task replaces just that step with 1–3 new actions, shown before anything changes.

## Deleted items
Deleting moves a habit or task to Deleted (with an undo right away). It can be restored for 30 days, then it is removed for good.
