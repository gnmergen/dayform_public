# Dayform: Look & Feel Spec (v0.7, "Quiet luxury")

**Direction:** Quiet luxury. Calm, warm, companion-not-task-manager. Warm ivory paper, linen cards, deep sage progress, bronze hairlines, a serif voice for the date and screen titles, rounded shapes, and reassuring copy. This replaces the earlier Editorial / Swiss direction (square corners, oversized numerals, all-caps labels, streaks, heavy ink rules).

This is the source of truth for how Dayform looks. Everything below is **decided** unless marked *open*. The visual reference is the "Quiet luxury" mockups (Today, Progress, Break it down, Thinking, each in light and dark). A change that alters a rule here (a new color, shape or component) updates this file in the same change.

**Changes since v0.6:** check-ins (a "How are you feeling?" sheet on app open, a check-in page, a Today card, a "How you've felt" screen, reminders and their settings; the Today card shows feeling icons over their window names with a text-free arrow to the week, the Progress card a glyph per day, and "How you've felt" a week grid, mix legend and an "Add a check-in" strip under the week selector) with five hand-drawn glyphs and a muted palette of five feeling tints; the Tasks "Help me plan" row is now a sage-tinted card with its own bar glyph; Progress stat numerals use `FitText` so "10+/10+" is never clipped.

**Changes since v0.5:** haptics are a small composed vocabulary (soft click on check, a gentle rise on completion, light ticks for steppers, page snaps and chips, a low thud on drop, a soft double knock on delete) that follows the system touch-feedback setting; Habits can be reordered by dragging a handle as well as with the arrows; the page being swiped now shrinks 12% (was 4%).

**Changes since v0.4:** the four tabs are a swipeable pager with spring settling; dark palette softened (warm charcoal, not near-black); tab order is Today, Tasks, Habits, Progress; Today marks Habits and Tasks with shape glyphs; Tasks has a separate "Feeling stuck?" card and a "Help me plan" row; "What first?" is now "Prioritize"; daily reassurance quotes vary by day; digits use Inter so Cormorant's "1" never reads as "I"; tasks complete themselves when every checklist step is ticked; Habits page can check off habits and step count habits; form fields are rounded outlined boxes with bold labels; categories grew from five to ten; tracking choices are "Check off" and "Count up".

**Changes since v0.3:** art direction switched to Quiet luxury; streaks replaced by "showed up" counts; Cormorant Garamond added; palette, shapes and every screen restyled; floating "+ New" pill; goal habits use an inline stepper; Break it down working and steps screens redesigned; section 2 contrast table recomputed.

## 1. Principles
1. **Calm over clever.** Nothing scolds, nothing shouts. A quiet day is described, never penalized ("A steady week", "had a quieter week").
2. **Type carries the story.** Hierarchy comes from size, weight and position. A serif voice for titles and reassurance lines; a clean sans for everything functional.
3. **Soft, rounded, warm.** Linen cards and pills, hairline dividers, no shadows or elevation (the one exception is a row lifted while it is being dragged).
4. **No number outshouts the sentence.** Hero numerals are 40sp, stat numerals 32sp.
5. **Never color alone.** State is always shape, mark or wording as well as color.
6. **Quiet motion.** Short, functional, no bounce, no looping decoration; reduced motion is honored.
7. **Rows never wrap awkwardly.** Chips and tab labels are single-line; text that must fit uses `FitText`.

## 2. Color
Tokens live in `core/designsystem/Color.kt` (`DayformColors`); screens never hard-code a hex.

| Role (`Dayform.colors.*`) | Light | Dark |
|---|---|---|
| `background`: paper | `#F5F2EA` | `#2A2926` |
| `surface`: linen card | `#EDE7DA` | `#34322E` |
| `ink`: text, icons | `#2B2A27` | `#EDE7DA` |
| `inkMuted`: secondary text | `#6B6155` | `#B1A898` |
| `accent` / `onAccent`: sage, progress and done | `#5E7A5A` / ivory | `#7A9775` / charcoal |
| `sand`: bronze accents and indicators | `#B8975A` | `#C0A06A` |
| `clay`: warning, **amber** (never red) | `#8A5A1E` | `#D9A45B` |
| `rule`: hairlines, card borders | `#D9D2C3` (card border `#DDD5C5`) | `#45433E` |
| `edge`: control outlines (3:1) | `#8B7E6F` | `#958C7C` |
| `track`: bar tracks, card dividers | `#D2C9B6` | `#4D4B45` |

### Feeling tints
One muted tint per feeling, `Dayform.colors.mood(mood)` (the code keeps the name `Mood` internally), used **only** as a soft tile behind the glyph (17% alpha) and as a bar or segment fill on the "How you've felt" screen. Meaning is always the glyph shape plus the written name, never the tint.

| Feeling | Glyph | Light | Dark |
|---|---|---|---|
| Foggy | cloud over a line | `#66717D` | `#9AA6B2` |
| Low | single drop | `#9A626B` | `#CC9AA2` |
| Steady | leaf | `#5E7A5A` | `#7A9775` |
| Upbeat | sun | `#9A6F22` | `#D9A45B` |
| Restless | spiral | `#74639A` | `#A99BCB` |

Glyphs are our own line drawings on a 24-unit grid, 1.8 stroke, round caps and joins (`core/ui/MoodGlyphs.kt`). Tile sizes: 44dp (page), 40dp (pop-up), 44dp (Today wells), 28dp (Progress card, week grid, mix rows); corner radius is 32% of the tile.

### Contrast (WCAG; text needs 4.5:1, graphics and control boundaries need 3:1)
| Pair | Ratio | Use |
|---|---|---|
| Ink on paper / on linen | 12.8 / 11.6 | Body text |
| Muted on paper / on linen | 5.4 / 4.9 | Secondary text |
| Amber on paper / on linen | 5.3 / 4.8 | Overdue and warning text |
| Edge on paper | 3.5 | Control outlines, unchecked boxes |
| Sage on paper | 4.3 | Fills, rings, marks. Not for small body text |
| Bronze on paper | 2.5 | **Decorative only** (tab indicator, hairline accents), never text |
| Track on paper | 1.5 | Decorative track behind a progress fill only |
| Dark: ink / muted / sage / edge / amber / bronze on charcoal (`#2A2926`) | 11.8 / 6.2 / 4.5 / 4.4 / 6.5 / 5.9 | All pass for their roles. On the linen card (`#34322E`): 10.4 / 5.4 / 4.0 / 3.8 / 5.7 / 5.2 |

Dark `onAccent` and `onSand` are the deep charcoal `#1F1E1B`. The dark paper is deliberately a soft warm charcoal; pure near-black was too harsh.

### Rules that follow
- Text is always `ink`, `inkMuted` or amber. Never bronze, never a track color.
- Anything the person must see or tap (checks, chips, fields, buttons) has an `edge` outline or a solid fill.
- Warnings are amber with wording ("Overdue since Nov 11"). There is no red; destructive actions use the same amber plus a confirmation dialog.
- State is never color alone: done = sage fill with a check; missed = soft ring; skipped = outline with a dash; future = short dash; today = heavier outline.
- No Material dynamic color or default Material purple: every Material component is re-coloured from `DayformColors`.

## 3. Typography
**Cormorant Garamond** (`res/font/cormorant_garamond.ttf` and `_italic.ttf`, variable, used at weight 500; OFL license in `licenses/Cormorant-OFL-LICENSE.txt`) for the date, screen titles and reassurance lines. **Inter** for everything functional. Variable weights use `FontVariation.weight` (requires `@file:OptIn(ExperimentalTextApi)` in `Type.kt`; minSdk 26).

| Style (`Dayform.type.*`) | Size | Use |
|---|---|---|
| `display` / `headline` | Cormorant 34sp, weight 500 | Today's full date, screen titles (compact: one line) |
| `numeral` | 40sp (52sp for the Progress hero) | Hero numerals. **Always Inter**: Cormorant's "1" looks like a capital I |
| `numeralMedium` | 32sp | Stats, and the italic reassurance line on Today |
| `numeralSmall` | 28sp | Row and stage numerals |
| `title` | 22sp semibold | Section titles |
| `rowTitle` | 17sp medium | Habit and task names in rows |
| `body` / `bodyStrong` | 16sp | Notes, descriptions, step text |
| `action` | 14sp semibold | Buttons, text actions, section headers |
| `label` | 13sp, **sentence case** | Meta lines, captions, units ("5 min", "Due today") |

- Italic Cormorant is for reassurance lines only. The line on Today and Progress comes from a rotating set (`core/ui/Quotes.kt`, string-arrays `quotes_*`): one line per day, picked by date, and on Progress by how many days the person showed up that week (steady / mixed / quiet).
- Digits inside serif titles (the Today date) are drawn in Inter at normal weight (`withSansDigits` in `Layout.kt`).
- **Field and section labels** are 14sp semibold ink (`FieldLabel`), not the muted 13sp `label`.
- Labels are never forced to uppercase.
- System font scaling is respected. Titles are capped at 1.3x (`LimitedFontScale`); big numerals in narrow columns use `FitText`. Everything else scales fully.

## 4. Shape, layout and spacing
- **8dp base unit**, 24dp outer margins (`Grid.Margin`).
- **Cards** 20dp radius on linen with a 1dp `rule` border. **Dialogs** 28dp. **Menus** 16dp. **Calendar cells** 10dp. **Mini checks** 6dp.
- **Buttons and chips are pills.** Primary buttons are 52–56dp tall and full width where they end a flow. Outlined pills use a 1.5dp `edge` border and are 48dp minimum.
- **Checks:** habits use a 28dp circle, tasks an 8dp-rounded square, both inside a 48dp target.
- **Dividers** between rows are 1dp `rule`; dividers inside a linen card use `track`.
- **Section header:** 14sp semibold title, "1 of 3" in 13sp muted on the right, hairline beneath.
- No shadows, gradients or elevation, except the soft shadow under a row being dragged.
- Screen skeleton: small top row (Dayform menu) → serif title with one muted line beneath → content → floating "+ New" pill bottom-right on Today, Habits and Tasks (list bottom padding 96dp so it never covers a row).
- Touch targets are at least 48dp.

## 5. Components
All shared components live in `core/ui/`. Build new screens from these; add a new one here only when none fits.

| Component | File | Notes |
|---|---|---|
| `Label`, `Rule`, `ScreenTitle`, `Grid`, `LimitedFontScale` | `Layout.kt` | Basics of every screen |
| `TextAction` | `EditorialControls.kt` | Plain text action, 48dp target |
| `EditorialButton` | `EditorialControls.kt` | Primary pill, 52dp, `enabled` supported (disabled, never hidden) |
| `OutlinedPillButton` | `EditorialControls.kt` | Secondary pill, 1.5dp `edge` outline, 48dp |
| `ToggleChip` | `EditorialControls.kt` | Pill; selected = ink fill. `compact` = one line, no wrap; `horizontalPadding` overrides the default. Rows of filter chips use equal weight and never scroll |
| `SquareCheck` | `EditorialControls.kt` | Circular option for habits, rounded square for tasks, 48dp target, soft-click haptic (lighter on uncheck) |
| `UnderlineField` (name kept) | `EditorialControls.kt` | Labelled rounded outline, 14dp corners, 1.5dp `edge` border, 56dp minimum; border turns sage and 2dp when focused. Notes fields are three lines tall |
| `FieldLabel` | `EditorialControls.kt` | 14sp semibold ink label above fields and chip groups |
| `FloatingNewButton` | `NewButton.kt` | "+ New" pill, 48dp, bottom-right, opens Add habit / Add task |
| `ChecklistRow`, `ChecklistEditRow`, `MiniCheck` | `ChecklistControls.kt` | Checklist lines; mini check 6dp rounded with `edge` outline |
| `HabitCheckRow` | `HabitCheckRow.kt` | 17sp name, 14sp meta, compact week dots, optional `trailing` (goal stepper replaces the check) |
| `GoalStepper` | `HabitDayDialog.kt` | "5/8" pill, 48dp tall, 44dp − / +; the unit is spoken in the content description. Light tick per step, a firmer confirm on the step that reaches the goal |
| `DayformHaptics` | `DayformHaptics.kt` | `rememberDayformHaptics()`; `checked(on)`, `confirm()`, `tick()`, `detent()`, `pickUp()`, `drop()`, `reject()`. All haptics go through it, so the vocabulary is tuned in one file |
| `DayformSwitch` | `EditorialControls.kt` | 52×32 pill switch, 48dp-high target; on = sage track, off = `edge` outline. Always given a content description |
| `MoodGlyph`, `MoodTile` | `MoodGlyphs.kt` | The five line glyphs and the tinted tile around them; also the feeling and window names (`Mood.label()`, `CheckInSlot.label()`) |
| `MoodChoiceCard` | `MoodChoice.kt` | Selectable radio row: tile, name, one-line description, radio mark. Selected = sage 12% fill and 1.5dp sage border. `compact` is the pop-up size |
| `DayCellView`, `WeekStrip`, `DayDot` | `DayIndicators.kt` | Round cells; compact mode uses 8dp dots, future days a 8×2dp dash |
| `StatRow` | `StatRow.kt` | Stat numerals, sentence-case captions |
| `FitText` | `FitText.kt` | Single-line text that shrinks to fit |
| `EditorialTabBar` | `EditorialTabBar.kt` | 68dp, 13sp labels, 18×2dp bronze indicator under the active label |
| `DayformMenuButton` | `DayformMenu.kt` | "Dayform" menu top-left (Settings, Deleted), 15sp label, 16dp rounded dropdown |
| `UndoBar` | `UndoBar.kt` | Appears a few seconds after a delete |
| `DeleteConfirmDialog` | `DeleteConfirm.kt` | Destructive action in amber |
| `HabitDayDialog` | `HabitDayDialog.kt` | One day of a habit: note, skip, numeric goal |
| `TimePickerDialog` | `TimePickerDialog.kt` | Material picker re-coloured; display text uses `numeral` |
| `ImportancePicker` | `ImportancePicker.kt` | Ten category chips (Health, Money & legal, Work, Family, Learning, Home, Errands, Social, Personal, Creative) with a "suggested" hint. The name-based suggester knows all ten |

Retired: `SegmentedProgress`, `WeekChart`, `TrendSection`, `WeekSummaryLine`, the streak rail, strong ink rules, all-caps `Label` styling. (Some of this code may remain unused until a cleanup pass.)

## 6. "Showed up" instead of streaks
A day counts as **showed up** if at least one due habit was done. A missed day resets nothing and is never shown as a failure. Logic: `core/domain/ShowedUp.kt` (`daysInRange`, `weekTarget`), tested in `ShowedUpTest`. The old `StreakCalculator` is kept so its tests still pass but no screen shows a streak.

## 7. Screens
| Screen | File | Design |
|---|---|---|
| Today | `feature/today/TodayScreen.kt` | Full date as serif title ("Thursday, Nov 19", one line). Summary card: sage ring with the count, an italic quote of the day, "N to go. {Habit} is a good place to start." Sections (Habits, Tasks) with "1 of 3" counts and a hairline beneath; each header carries a small bronze shape glyph (outlined circle for Habits, rounded square for Tasks) matching the checks below it, and Tasks gets extra space above it. Habit rows with a 7-dot week trail and "N of M this week". Goal habits show the stepper in place of the check. Floating "+ New". **First under the date: the check-in card** (`TodayCheckInCard`: a 24dp-rounded strip with a sage wash (10% fill, 35% sage border). Three equal columns, one per window, each a 44dp well over its window name (Morning, Afternoon, Evening in 12sp muted). A finished window shows its feeling glyph tile; an open one a dashed well with a plus; a window not yet open a short dash. An empty 40dp counterweight on the left balances a slim right arrow on the right (20dp line arrow in a 40dp target, muted, vertically centered on the strip, no text, spoken label "Your week") that opens "How you've felt". Any window that has started can be tapped to answer or change it, including a missed one; a window that has not opened is inert. No bell or settings link here: reminder settings live under Settings → Check-ins). Window names are never clipped: they sit in unclipped columns, one line, 12sp |
| Check-in sheet | `feature/checkin/CheckInSheet.kt` | Modal bottom sheet on app open: window name ("Morning", no time range), title "How are you feeling?", "Skipping is always fine.", five compact choice rows (nothing preselected), optional note field, **Not now** and **Save** (disabled until a choice), "Saved only on this phone." Swiping it away counts as Not now |
| Check-in page | `feature/checkin/CheckInScreen.kt` | The same choice with roomier rows and longer descriptions, a three-line note field and Save (Update when the window is already answered). Reached from the Today card (any window that has started) and from the "Add a check-in" row on "How you've felt" |
| Check-in settings | `feature/checkin/CheckInSettingsScreen.kt` | Switches for "Ask when I open the app" and "Quiet reminders"; three time rows (window, time, own switch); footnote "Missing a check-in is fine." Notification permission handled like the weekly summary |
| How you've felt | `feature/mood/MoodScreen.kt` | Title "How you've felt", the Progress-style week selector pill, a serif-italic summary line ("Mostly steady, with some upbeat moments."), then cards: a week grid (windows down the side, days across; each answered window is its 28dp feeling tile, an empty one a dash; tap a day for its check-ins and notes), "The mix this week" (one segmented 10dp bar plus a legend row per feeling with "2 of 10"), "Last four weeks" (one segmented 12dp bar per week), "At a glimpse" sage card with a serif-italic title (only after 3+ answers in a window), and the centered privacy line. **Directly under the week selector** sits an "Add a check-in" strip in the same sage wash as the Today card (24dp corners, 10% sage fill, 35% sage border): only the words, serif italic 24sp, centered, with no plus well and no arrow; it opens the check-in page for the current window. Reminder times are not on this screen; they live in Settings → Check-ins |
| Habits | `feature/habits/HabitsScreen.kt` | Serif title, "N active", 17sp names, week strips, reorder (drag handle plus ▲/▼), archived section, floating "+ New". **Check off here too:** a round check on the right for habits scheduled today with no goal or checklist; count habits show the "3/8" stepper; checklist habits open their detail |
| Habit detail | `HabitDetailScreen.kt`, `HabitMonthCalendar.kt` | "This week" and "Showed up last 30 days" stats, rounded month calendar |
| Habit edit | `HabitEditScreen.kt` | Rounded outlined name and note fields; category (ten chips); tracking **"Check off" / "Count up"** (count reveals daily goal and unit); checklist; repeat; reminder. Bold 14sp section labels |
| Tasks | `feature/tasks/TasksScreen.kt` | Serif title, "N due today". Three equal-width, non-scrolling filter chips (Today, Upcoming, Completed; counts above 99 show "99+"). Due line in muted, **amber when overdue**: "Overdue since Nov 11", "Due today", "Due tomorrow", "Due Nov 24", "Done Nov 11". "Feeling stuck?" card and a "Help me plan" card with its own look: sage 13% fill, 1dp sage border, 44dp sage tile with three shortening bars, semibold title, sage chevron (section 8), floating "+ New". Ticking the last open checklist step completes the task; unticking a step reopens a finished one |
| Task edit | `TaskEditScreen.kt` | Same form style as Habit edit: rounded outlined title and notes fields, category, checklist, due, repeat, linked habit |
| Progress | `feature/progress/ProgressScreen.kt` | Week selector with chevrons; hero "3 of 4 days you showed up"; seven-day trail of round marks (sage check, soft ring, dash ahead); stats card (numerals shrink with `FitText`, so "10+/10+" always shows in full); **"How you've felt" card** (surface card: title and one-line summary with a "›", then seven 28dp glyph tiles, one per day showing that day's most common feeling or a dash; opens "How you've felt"); per-habit rows with compact dots; "showed up" trend bars with two plain sentences |
| Break it down | `feature/breakdown/BreakdownScreen.kt`, `ModelCard.kt` | See section 8 |
| Prioritize | `PriorityScreen.kt` | Title "Prioritize", one-sentence intro, one linen card of rows: muted number, "Start here" with a sage dot on the first, 17sp name, caption = reason · category (amber when overdue), "›". Top-right "Help me plan" |
| Settings | `feature/settings/SettingsScreen.kt` | Theme, week start, weekly summary (with a notification-settings action if blocked), a "Check-ins" card (sage 13% fill, 1dp sage border, 20dp corners, a Steady glyph tile, semibold title, muted "Pop-up and reminders", sage "›"; the whole card opens the settings), equal-weight Export / Restore (disabled while busy), AI model, short About |
| Deleted | `feature/deleted/DeletedScreen.kt` | Restore or delete forever; purged after 30 days |

## 8. AI surfaces
AI Task Breakdown is on-device (Gemma via LiteRT-LM) and lives only inside Tasks, never on Today.

- **Feeling stuck? (top of Tasks)** is its own feature, visually apart from the planner: a linen card with a serif italic 26sp title, one body line ("Not sure what to do first? Look over your tasks and I'll suggest a place to begin.") and a full-width outlined **Help me prioritize** pill. It does not mention that it runs on the phone.
- **Help me plan** sits beneath it as its own sage-tinted card (13% sage fill, 1dp sage border, 20dp corners; a 44dp sage tile holding three shortening rounded bars, a semibold title, "Turn a big task into small steps.", a sage "›"); it opens the breakdown flow. Buttons never say "Break it down" or "What first?" any more; the screen title of the flow stays "Break it down".
- **Input page:** "Task" and "Details (optional)" are labelled rounded outlined fields (14dp corners, 56dp / 96dp). "Or pick one of your tasks" is a 14sp semibold label above a 16dp-radius linen card of task rows (17sp names, `track` dividers, a sage dot on the chosen one). "Next" is a full-width pill, visible but disabled until it can proceed.
- **Questions page:** the task name under the title, then each question at 17sp medium with "· Optional" inline in muted 14sp (no "tap again to clear" hint), pill chips beneath, and a full-width "Make a plan" pill. An optional model question follows with answer chips and Skip.
- **Thinking screen:** "Thinking it through" in serif, "Step N of 4" with the stage list (`StepMark` per stage: done, current, upcoming), a 3dp moving bar (static when animations are off), an outlined pill **Stop** button, and "kept if you stop".
- **Steps page** (title, then the task name at 20sp medium ink):
  - Answers as small outlined 13sp chips with an underlined "Change answers" action on its own row.
  - **Plan size:** a pill segmented control (48dp, 1.5dp `edge` border, selected segment filled with ink) with "How finely the steps are split."
  - **Steps:** header with "About N min in total" on the right and "Tap a step to edit it." beneath. One 20dp linen card of numbered rows (index 14sp muted, editable 16sp text, "N min" 13sp muted). The first row is marked "Start here" with a sage dot. The tapped or focused row shows **Smaller** and **Remove**. "+ Add a step" closes the card. Large tasks keep the staged layout (stage rows, Steps, Keep, reorder).
  - **Ask for a change:** a labeled 56dp rounded input with the **Change** button inside it at the trailing end (hint "e.g. I pay by check, not online"), and the note "Steps you've edited stay as written. Removed steps won't come back."
  - **Save:** full-width 56dp "Use as checklist" pill with "Adds N steps to {task}." centered beneath; "Add to checklist" appends instead of replacing.
- **Model card:** explains the one-time ~2.6 GB download plainly; progress is a 4dp bar on a `track` colored track.
- While the model works, say what it is doing in words. No spinners.
- AI suggestions are always marked as suggestions and are editable.

## 9. Interaction and motion
- Press feedback is a soft surface tint; no ripple.
- Check-off: the mark fills, a soft haptic click, the progress ring advances. Completed text gets a line-through. No bounce or confetti.
- Long-press on a row = delete (with confirmation); an undo bar follows. Deleted items stay in Deleted for 30 days.
- **Swipe between tabs:** the four core tabs are one pager (`navigation/HomePager.kt`), in the order Today, Tasks, Habits, Progress. Pages follow the finger one to one; on release a spring (damping 0.9, medium-low stiffness, no bounce) settles on a page. A slow drag commits past 30% of the width, and a quick flick always advances one page, so both feel natural. The page leaving or arriving fades by up to 35%, shrinks 12% and tilts 4 degrees, which gives the drag depth. Tapping a tab animates with the same spring, and the tab bar follows the target page the moment a swipe commits. The pager is hosted above the navigation graph, so the open tab survives a trip to an edit or detail screen. Vertical scrolling is unaffected. Detail, edit and Help me plan screens are not part of the pager.
- **Reorder (Habits):** Reorder shows a six-dot handle on the left of each active habit and keeps the ▲/▼ arrows on the right; the top-right action becomes Done. Dragging the handle lifts the row onto a linen card with a soft shadow while the others slide aside; the order saves on release. The arrows stay for precise and accessible moves, and the handle has a spoken label.
- **Haptics:** sparse and soft; a tap is felt, never buzzed. Everything goes through `DayformHaptics` and follows the system touch-feedback setting (no in-app toggle). On Android 11+ with a capable motor each moment is a composed effect; otherwise the nearest system effect is used.
  - Check: soft click with a faint settle; uncheck: one light tick.
  - Task closes (last checklist step) or a daily goal is reached: a gentle rise into a clean click.
  - Stepper step, page snap, filter chip: a light tick. Page snap fires as the pager lands on a new page.
  - Reorder: firm click on grab, faint detent per swap, low thud on drop.
  - Delete confirmed: soft double knock.
  - Choosing a feeling: a light tick; saving a check-in: the confirm click.
  - None on scrolling, typing or opening screens.
- **Check-ins are never pushy.** The sheet shows once per window and only on the home screen; a missed window just moves on with no catch-up prompt and no streak. Reminder notifications use a separate low-importance channel (no sound) and fade after three hours.
- Screen changes: 150ms fades. Reduced motion is honored via the system animator scale (`ANIMATOR_DURATION_SCALE == 0`).
- Long lists inside a row (a task checklist) show the next 3 open items with "Show all N".

## 10. Copy tone
Check-in copy is plain and kind: "How are you feeling?", "Not now", "Add a check-in", "Saved only on this phone."; we never say "mood", since the app records how a person felt, not their mood; feelings are named as states, never judged good or bad.

Reassuring, specific, never scolding. Prefer "N to go" to "N left", "showed up" to "streak", "quieter week" to "missed". Overdue is stated plainly in amber with the date. Buttons say what they do ("Use as checklist", "Rewrite steps").

## 11. Implementation mapping (Android / Compose)
- Tokens in `core/designsystem/`: `Color.kt`, `Type.kt` (including `rowTitle`), `Theme.kt` (`Dayform.colors` / `Dayform.type`, rounded shapes, ripple off, no dynamic color).
- Theme: System / Light / Dark, chosen in Settings.
- `@DayformPreviews` renders a composable in light and dark side by side.
- Strings in `res/values/strings.xml`; no hard-coded user-facing text in composables.

## 12. Working on the UI
- Change colors and type **only** in `core/designsystem/`.
- Reuse `core/ui/`; add new patterns there with a `@DayformPreviews` preview.
- UI changes include screenshots in **light and dark**, and at a large system font size when text layout changes. Compare against the Quiet luxury mockups, not from memory.
- Check contrast against section 2 for any new color pairing.

## 13. Open
- *Open:* the dark theme has an on-device pass for Today, Tasks, Habits, Progress, Help me plan and the forms; Settings, Deleted and the dialogs are not yet checked.
- *Open:* check the feeling glyph and tint pairs on their 17% tiles against 3:1 in light and dark (the name next to each glyph carries the meaning, so this is polish).
- *Open:* check-ins are not yet in backup/restore.
- *Open:* tune haptic strengths and timings on real devices (and decide on streak-milestone haptics).
- *Open:* large-font and TalkBack pass on the new screens.
- *Open:* Habits week strip still uses larger cells than the compact dots on Today.
- *Open:* legend swatches on Progress vs the round calendar cell shape.
- *Open:* checklist habits show no control on the Habits page (progress only on Today and in detail).
- *Open:* remove unused Editorial-era code (`SegmentedProgress`, `WeekChart`, `TrendSection`, `WeekSummaryLine`, `SizeChips`).
