# Growth plant

The growth plant is a living picture of a person's journey with Dayform, drawn on the Progress page. It grows from the first five things they ever created to today, one leaf at a time.

## Philosophy: a journey, not an achievement system

The plant shows how far things have grown, not how well someone is doing. It exists to be calm and kind, so it follows a few firm rules:

- **No numbers on the plant.** No scores, levels, counts or percentages. Numbers stay in the analytics below it.
- **Nothing to unlock.** No special blooms for streaks or totals, no rewards, no ranks.
- **Quiet periods are plain stem.** A stretch with nothing done is simply stem, never wilted, broken, grey or bare-looking. Nothing on the plant ever dies or shrinks.
- **A small plan fully done is a full leaf.** Leaf size reflects how much of that day's own plan got done, not how much was done in absolute terms, so light days are not punished.
- **Never color alone.** Anything the plant shows can be read in words: tapping a leaf tells that day in plain language.
- **Organic, not engineered.** The plant should feel grown, not drawn to a grid: the stem leans and bends, leaves vary a little, roots branch naturally. But it is a stem, not a vine: no loose, floppy leaves or curling tendrils.
- **Never a lone upright stalk.** Stems curve and end in a bud or a flower (a rule shared with the app icon).

## Where it lives

- Opening Progress always shows the usual page first: title, week selector, the week's summary card and the analytics. The plant never replaces or pushes down that content.
- **Roots** take hold of the week's summary card: a natural, branching root system that grows through and behind the card. Roots sit in front of the card along its top, sides and bottom edge and fade softly to behind it elsewhere. The cards are slightly translucent, so the roots show faintly through them while text stays fully readable.
- **The stem** rises from the roots beside the title, leaning gently, and continues upward.
- **Scrolling down** (the finger moves down) from the top of Progress reveals the plant above the title. Older history is further up; the very top is the first flower.
- Leaving the Progress tab and coming back always returns to the usual page.
- Before a person has created five tasks or habits, the plant is a **seedling**: a short curving sprout with two seed leaves, a closed bud and small roots.

## How it grows

- **One leaf per day something got done.** The day's plan is the habits scheduled that day plus the tasks due that day. Anything else checked off that day also counts as done, capped at the whole plan. A day with nothing planned but something done counts as fully done.
- **Leaf size** follows the share of the plan that got done (about 0.8 to 1.75 times a base leaf).
- **Buds** mark days on which tasks were finished.
- **One month flower** marks the start of each month after the first, on a short stalk from the stem.
- **Direction of time:** newest growth is at the bottom, by the roots; the plant gets taller as time passes and the first flower moves further up.
- **Month markers:** each month's name and a fine dotted line sit where the month begins.
- Everything is computed from the person's own data on the device; the layout is deterministic, so the plant looks the same every time it is opened.

## The first flower

- The first five tasks or habits ever created form the first flower at the very top: five amber petals, the same rosette as the app icon.
- It is **fixed** once the fifth item exists. Deleting one of those items later never changes it.
- Beside it, the five names are set like a label in a pressed-flower book: a small spaced heading ("The first five"), a fine bronze rule, and the names in serif with roman numerals i to v, in the order of the petals. There is no box; a soft wash of the page color keeps the names readable where the plant grows behind them.
- **Each petal is one of the five.** Tapping a petal (or its name) lights that petal with a soft glow, fades the other names, and shows the date that item was created. Nothing more, since the names are already shown. Tapping again goes back.
- The stem bows into the center of the flower from below right, the way it does in the app icon.

## Shape and look

- **Stem:** thickest where it meets the roots and thinning smoothly upward to the first flower. Its color runs from root bronze at the base into green within a short distance, then lighter green higher up. It leans in a slow curve with a shorter bend on it, mostly heading upward.
- **Leaves:** each grows on a short stalk from a slight swelling on the stem and has a faint lighter vein. Leaves alternate sides (now and then two in a row on one side) and stand firm: angle, size, width and curl vary only a little, taken from the date itself.
- **Flowers and buds** use the app icon's own shapes. Every flower and bud has a faint glow in its own shape, never a circle.
- **Month flower colors** rotate through dusty rose, lavender, peach, cream and mist blue. The color carries no meaning. Amber is kept for the first flower. The cream petals get a thin, soft edge so they do not blur into the light background.
- **Stem color is plain green.** Mood is not painted onto the plant; it stays in the "How you've felt" analytics and in the words shown for a tapped leaf.
- **Spacing:** a month flower keeps a clear zone around itself. Any leaf or bud that would sit inside it slides along the stem to the nearest free spot, keeping its side and angle.
- **Weight:** bold, never hairline.
- Light and dark themes use the same shapes with theme-appropriate greens, bronzes and glow strength.

## Interaction

- **Tap a leaf** to light it up (a soft glow hugging the leaf and a brighter blade, never a ring or box) and see that day in words: what got done and how it felt. Tap again or elsewhere to close.
- **Tap a petal** of the first flower to see when that item began.
- **A one-time hint**, "Scroll down to see how you've grown.", appears under the title once the plant has 14 leaves, and goes away for good the first time the person scrolls into the plant.

## Accessibility

- The first flower reads as one sentence: when the journey began and the first five.
- Each month reads as one sentence, for example "November: you showed up on 18 days", instead of hundreds of separate leaves.
- Everything colored on the plant can also be read as text.

## Data and storage

- The plant is built from data Dayform already keeps: habits and their completions, tasks with due and completion days, and mood check-ins.
- It stores only three small values of its own, in the app's settings store on the device: the first-flower date with the five names and their creation days, and whether the one-time hint was seen.
- Nothing about the plant leaves the device.

## Performance

- Each month of the plant is one item in the Progress list, so only the months on screen are drawn.
- Roots are one fixed, pre-drawn shape that scales with the card; the stem and roots share one anchor point so they line up on every screen size.
