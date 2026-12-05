# Dayform: Behavior Spec

The rules behind what Dayform shows. They are implemented as pure functions (mostly in `core/domain`) and covered by unit tests.

## Days and weeks
- A **day** is a local calendar date; it rolls over at local midnight. Dayform follows the phone's time zone and checks the date again whenever it comes back to the screen, so a new day, a clock change or a trip across time zones shows at once.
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

## "Showed up" instead of streaks
- A day counts as **showed up** when a habit was done or a task was finished that day. The growth plant follows the same rule.
- Missing a day resets nothing and is never shown as a failure. There are no streaks, no "missed" and no "slipped" anywhere in the app.
- Statistics start on the person's first day, so a new person never sees empty weeks from before they began ("Days showed up, last 5" rather than "last 30").
- The **fullest day** of a week is the one with the most habits and tasks done; it is only named when one day clearly leads.
- One habit's own page counts that habit alone.

## Today
- **The ring** counts what is due today: habits due today, tasks due today, and tasks finished today (an older task finished today joins today's done, so the ring only ever grows). Beside it: "N to go" and "Focus on X first." (the top of the Focus ranking), or "All done for today". The day's quote sits on one line under it.
- **Older tasks** (open, due before today) are never in the ring or today's counts. One quiet line, "N older tasks", opens them in place.
- **Tasks with no date** sit behind a folded "No date (N)" line.
- The check-in strip comes first under the date; habits come before tasks.
- Today never shows the AI helpers.

## Tasks
- **Due:** an optional day and an optional time on that day.
- **Lists:** Today (due today, finished today, and an Older section for open tasks from earlier days), Upcoming (due later, soonest first, then tasks with no date), Completed (most recent first).
- **Older, not overdue.** A task from an earlier day is "older". Its date is said in plain words ("Was due yesterday", "Was due Monday", "Was due Nov 21") in a calm slate color, never "overdue", never red or amber.
- **Ordering:** by due day, then due time, then creation.
- **Checklists:** a task's checklist holds steps and, for plans made by Simplify, stage headings. Headings are never ticked or counted. Ticking the last open step completes the task; unticking a step on a completed task reopens it.
- **Folded rows:** a task with steps shows only its next open step (with "Stuck?" at the end of that line) and one summary line ("2 of 12 done · 9 more") that opens the whole checklist.
- **Repeating tasks:** completing one moves it to its next due day instead of closing it: the first repeat step after the old due day that is later than today, so a task done late never comes back already late. A repeating task left open is moved forward when a new day starts to this period's day (a daily task to today, a weekly Monday task to this Monday), never more than one interval behind, and its ticks are cleared. A monthly task belongs to its own day of the month: on the 31st it lands on the last day of a shorter month and returns afterwards (Jan 31 → Feb 28 → Mar 31). Changing its due date moves it to the new day.
- **Categories:** suggested from the title as the person types and accepted silently; the person's own choice is never overwritten.
- **Quick add:** "+ New" opens a small sheet: the words and Today / Tomorrow / No date. "More options" carries the typing into the full editor.
- **Editors:** the task editor shows the title and the day; the habit editor shows name, schedule, reminder and tracking. Everything else (notes, steps, time and reminder, repeat, habit link, category) is folded under "More options", which opens by itself when something there is already set.

## Welcome back
- When the app opens after **3 or more days away**, or with **5 or more older tasks**, one sheet offers what was waiting. It never appears when nothing waits, and never twice in one day.
- Each older task gets one decision: **Today**, **Next week** (the first day of the next week) or **Let go** (moves to Deleted, with undo inside the sheet). "Move all to next week" settles the rest at once. Habits need nothing: they already forgive.
- Only one sheet opens at a time: the first run, then Welcome back, then the check-in pop-up.

## First run
- Shown once, on a phone where Dayform holds nothing yet. Every step can be skipped, and "Skip setup" leaves at any point keeping what was added.
- Steps: one habit (Drink water, Take medicine, Walk 10 minutes, Read 10 pages, Tidy for 5 minutes, or one of the person's own); one task (quick add's words and three dates); on a phone that can run the AI, a short introduction to Focus and Simplify with "Download on Wi-Fi" (the download runs in the background while the person carries on); reminders on or off (on asks for the notification permission and sets the habit's reminder at a time that suits it).
- Someone who already has habits or tasks (an update, a restore) never sees it.

## Reminders
- **Habit reminder:** a daily time; it only notifies if the habit is still open that day.
- **Task reminder:** at the due time, 10 minutes, 1 hour or 1 day before. A task with a due day but no time is anchored to 9:00 am on that day. Completing or deleting the task cancels it; a repeating task re-arms for its next due day.
- **Exact times:** with Android's "Alarms & reminders" allowed, task reminders use exact alarms; without it they may arrive a few minutes late. Some phones still batch alarms on a ~5-minute grid: an alarm that fires up to 5 minutes early notifies, an earlier one is set again, and one more than 3 hours late stays quiet.
- Alarms are set again after a reboot, an app update or a time or time-zone change.
- **Weekly summary (optional, off by default):** Sunday at 6 pm, "You showed up N of M days this week. Fullest day: X." A week with nothing done reads "A quiet week. Dayform is here whenever you're ready." Nothing is sent before the first habit or task exists.
- **The Notifications page** (Settings) shows what the phone really allows: notifications on or off (with the fix), exact times allowed or not, how many habit and task reminders are set, check-ins and the weekly summary. When notifications are off for Dayform, Settings says so plainly.

## Check-ins (how you've felt)
- **Windows:** morning 6:00 to 11:59 am, afternoon 12:00 to 4:59 pm, evening 5:00 to 9:59 pm (start inclusive, end exclusive). Outside them nothing is asked.
- **One answer per window per day.** The person picks one of five states (Foggy, Low, Steady, Upbeat, Restless) and may add an optional note (up to 500 characters). Answering a window again replaces the earlier answer.
- **Pop-up on app open (off for new installs):** when it is on and the app comes to the foreground on the home screen inside a window that is switched on and not yet answered, a small sheet asks once. After the third check-in, the Today card asks once whether to turn it on ("Ask me when I open the app?"); either answer closes the question for good. Nothing is preselected. "Not now" (or swiping the sheet away) is remembered for that window, so reopening the app does not ask again. It never appears over an edit screen.
- **Missing one is fine.** A window that passes unanswered is never asked about again; Today shows it as "Skipped" in muted text and the next window simply opens. There are no streaks, scores or reminders about gaps.
- **Today card** (first thing under the date): one well per window with its name beneath (Morning, Afternoon, Evening): the chosen feeling's glyph, a dashed plus while the window is open, a dash before it opens. Tap a window that has started to answer or change it, including one that was missed; a window that has not opened does nothing. A text-free right arrow at the end opens the week. Reminder settings are not linked from this card.
- **Reminders (optional, off by default):** a quiet notification at a time the person picks inside each window (defaults 8:30 am, 1:00 pm, 8:00 pm), each window with its own switch. It is skipped if that window is already answered, fades after three hours, and is re-armed daily and after a reboot, update or time change. A time chosen outside its window snaps to the nearest edge of it.
- **"How you've felt" screen:** an "Add a check-in" row directly under the week selector (opens the check-in page for the current window), then a one-line summary, then a week grid with a feeling glyph per answered window (dash when not answered). Tap a day to read its check-ins and notes. Also the mix of feelings, the last four weeks, and a "At a glimpse" sentence per window that appears only after at least three answers in that window. Check-in settings (pop-up, reminders and their times) are on the Notifications page in Settings. The week follows the week-start setting. The Progress tab links to it, and so does the arrow on the Today card.
- **Privacy:** check-ins are stored only on the phone and are part of the backup file the person exports.

## Focus ("What first?")
Ranks open tasks and today's unfinished habits. Deterministic: no AI involved. Today's "Focus on X first." is the top of this list.

`score = urgency (from the date) + category weight`

- **Category weights:** Health 40, Money 25, Work 20, Family 15, Learning 12, Home 10, unset 10, Errands 8, Social 6, Personal 5, Creative 5.
- **Urgency:**
  - from an earlier day: 70, plus 2 per day, capped at 10 days;
  - due today, or a habit due today: 70;
  - due later: 60 minus 8 per day left, never below 20;
  - plus 15 ("start now") when the open steps will not fit if started later (6 steps a day);
  - no date: 5, plus 1 per 4 days of age (capped at 28 days).
- **Essentials:** Health items due today or from an earlier day are pinned above everything else. A daily medicine always comes before late taxes; late taxes still come before ordinary things due today.

## Simplify (task breakdown)
Simplify turns a task into small, concrete actions. It lives on Tasks (the "Need a hand?" card and every open task's long-press menu, which opens with that task chosen), never on Today.

1. **Questions.** The person picks or types a task and answers fixed questions: how much time they have now (5, 15, 30 or 60 minutes), where they are with it (not started, started, almost done) and what is in the way (the first step, it feels too big, something is missing, avoiding it).
2. **One wait.** A quick check runs on the same page and may add one follow-up question with real answer options (tap one, type, or skip). Then one "Thinking" screen while the plan is made.
3. **Size.** The task is sized Quick, Medium or Large ("How big is this task?": a few minutes / an hour or two / several sittings). **Quick** tasks with nothing in the way are kept whole: one action, the task itself. With a blocker, quick tasks get 1–2 actions; **medium** 3–5; **large** tasks get 2–5 stages first, then up to 7 actions for the next coherent chunk (never an exhaustive project plan). These are limits, not quotas.
4. **First action:** chosen from the actual task, its stage and the person's progress: the smallest action that produces meaningful progress or removes an immediate obstacle (not the smallest possible action). About 2 minutes when that is natural, never a trivial or unrelated action to fit the time. Preparation is not progress: no default "open the app/file" step unless it is a genuine prerequisite. A thinking or deciding action leaves something visible.
5. **Order:** logical dependencies first; among the actions that can come next, the one needing the least effort or building the most momentum. Work with a natural order (reading, writing) starts with the next part in that order. Listing options is followed by choosing one, and a stage's actions together achieve that stage.
6. **No assumptions:** no specific people, tools or information the person has not mentioned; reasonable, tool-neutral actions instead.
7. **The person's situation steers the plan:** not knowing where to start → a meaningful entry point; overwhelmed → a smaller first scope, same goal; already started → continue, do not restart.
8. **What fits now:** the app adds up the actions' minutes; a "Fits in your N minutes" divider goes before the first action and a "Later" divider after the last one that fits.
9. **Editable:** everything can be edited, removed, made smaller or rewritten from the person's own words. Edited steps survive a rewrite; removed steps do not come back. Saving writes the actions as the task's steps (appended or replacing); a staged plan saves each stage's name as a heading above its actions.
10. **Coming back:** an unfinished plan is kept and offered once ("Continue your plan for X?"), never applied silently.
11. **Without the AI:** Simplify still gives a plan at once: a starter plan from a small set of templates (forms and taxes, cleaning, a message, a booking, studying, a move, a project, bills, shopping) or a general plan, shaped by the answers. On a phone that can run the model, an invitation to download it sits beside the plan; a phone that cannot is never nagged. If the AI fails, "Use a starter plan instead" is offered.
12. **Quick draft (optional):** with the AI installed, a Settings switch shows a starter plan at once while the AI thinks; the AI's plan replaces it, or "Keep this draft" stops there.
13. **Stuck?** on the next open step of a saved task offers new actions for just that step: with the AI, 1–3 written for what is in the way; without it, an instant split. The lines can be edited and nothing changes until "Use these".

## The AI model
- Gemma 4 E2B, downloaded once when the person asks (about 2.6 GB, Wi-Fi by default), then offline. Only phones with a 64-bit ARM processor and enough memory are offered it.
- The download is pinned to one published version and checked by size and SHA-256 before use; a file that does not match is deleted and the person is told to try again.
- The model is released from memory 3 minutes after its last use, or sooner when Android needs the memory, and reloaded on the next request.

## Deleted items
Deleting moves a habit or task to Deleted (with an undo right away). It can be restored for 30 days, then it is removed for good.
