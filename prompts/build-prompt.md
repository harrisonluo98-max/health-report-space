# Build Prompt — Personal Health Report Space

> Copy this whole file to Muse and add one line: "Build me a 'Health Report' Space just like this, using this build prompt, with data from my own Apple Health." No coding needed.
>
> English build prompt corresponding to sections 4–18 of the repository README (version 2026-12-06 Final), prepared 2026-12-06. Nightly refresh is 21 days and the blood-pressure middle range (120–139 / 80–89) reads "Slightly above the ideal range — keep an eye on it".
>
> Decided fixes applied in place (user-confirmed 2026-12-06, marked `[Decided 2026-12-06]`): sleep card follows Apple Health's new sleep card (score ring, not efficiency); music bar gets bottom padding + auto-hide on scroll down, no collapse button; per-item dots use each metric's own color; water conclusion only describes intake; COLORS now holds all 21 colors; random first track has code that avoids the last track. These override anything in the sections below that says otherwise.
>
> Use with the repository `README.md` for the full package (repo structure, quick start, publish steps, privacy, version notes).

---

## Prerequisites and Data Sources

- The user has an iPhone and an Apple Watch, and their health data is already synced to Muse (Apple Health connected). Before building, confirm the sync is live and can return recent daily metrics, sleep records, and workout records. If it can't, fix the connection first — don't build an empty shell.
- Every value must come from real data actually returned by Apple Health. No inventing, filling in, or estimating.
- Data is read via background tasks: only background tasks can run health data queries. After querying, save the results into the Space's own database; the frontend only reads saved report rows. Never let the frontend page read health data directly.
- Use the user's local time zone; all dates are local dates.
- Verified water / caffeine fields:

| Displayed as | Sync field | Unit conversion |
| --- | --- | --- |
| Water intake | `dietary_water_sum` | Already in mL — display as is |
| Caffeine | `dietary_caffeine_sum` | In grams; display in mg: grams × 1000, rounded |

---

## Page Order

The Space always reads top to bottom in this fixed order — do not rearrange:

1. Top: the summary area with charts and text (the big cards, see next section)
2. Middle: comparison analysis (overall conclusion first, then per-item analysis)
3. Daily comparison charts (four chart groups) and trend charts
4. Bottom: detailed daily reports and history sorted by date — tap any day to read that day's full report
5. The light music player stays on the page throughout, playing in the background while you read reports

There must be a manual "Refresh data" button at the top, running through the same refresh pipeline as auto-updates. On first open, when there is no report yet, offer a "Generate my first report" entry point and run one full backfill, generating history from the earliest synced day through today.

---

## Summary Cards

Every card follows the currently selected day — switching dates changes the whole page together. Cards use the new Health app style: big numbers, big icons, and plain-language explanations.

**Hard rule for titles (finalized 2026-12-05):** every card title (Fitness, Heart, Blood Pressure, Blood Glucose, Water, Caffeine, Blood Oxygen, Sleep) is bold and uses the primary text color — near-black in light mode, near-white in dark mode. Never use gray for titles; gray is only for subtitles and descriptions, or the title will blend into the subtitle and become unreadable.

### Fitness Card

- The Activity rings have three goals: Active Energy 500 kcal, Exercise 30 min, Stand 8 hours. The rings are drawn by completion percentage.
- Steps show today's value and the 7-day average; VO2 max is shown only when there is a value.

### Heart Card

- Shows average heart rate, heart rate range (today's low to high), resting heart rate, and walking heart rate, each with its 7-day average.
- A large heart on the right beats: a double-beat rhythm, with the period calculated from the selected day's average heart rate (60 ÷ average heart rate = seconds per beat). Small text under the heart states "Beating at X bpm". With no average heart rate, fall back to resting heart rate; with neither, it stays still.

### Blood Pressure Card

- Large text on the left shows today's blood pressure (e.g. 114/74 mmHg) and the 7-day average, with one plain-language conclusion underneath.
- A large red gauge icon on the right (arc, tick marks, needle), with the needle gently swaying: one full swing every 5 seconds, amplitude about ±26°.
- Conclusion wording: below 120/80, write "Within the ideal range"; 120–139 / 80–89, write "Slightly above the ideal range — keep an eye on it"; at 140/90 or above, flag it and advise measuring again before drawing conclusions.

### Blood Glucose Card

- Large value on the left, and a large orange droplet icon on the right, **with a floating animation**: gently drifting up and down with a breathing feel (a slight pulsing scale, about a 3.2-second cycle), in the same motion style as the blood pressure needle and the blood oxygen wind lines. It stops when the system has "Reduce Motion" turned on.
- Blood glucose records are usually few, and this rule matters most: if the selected day has a record, label it "Daily average" and show that day's value; if that day has no record, show the most recent real record, state clearly which day it was recorded, and explicitly write "No blood glucose record today" — never pass an old record off as today's.
- When there are records on two or more days, add a line in the card, "Range of days with records", giving the earliest to latest and the total number of days.
- Plain-language conclusions use the reference range 70–140 mg/dL, and note that records are few and for reference only.
- The 7-day blood glucose mini chart in the per-item comparison: days with records get bars; days without records get a short dash at the bottom (not a 0-height bar); plus a dashed line for the average of days with records (calculated only across days with records). When the window has only one record, the bar is still drawn at normal scale — don't let axis scaling squash it into a short stub; only when the whole window has no records do you show a single dashed line reading "No data yet".

### Blood Oxygen Card

- Large text on the left shows today's blood oxygen percentage and the 7-day average; on the right, a large blue wind icon, three lines drifting slowly one after another, staggered (about a 2.8-second cycle, staggered by about 0.45 seconds).
- Plain-language conclusion: 95%–100% reads "Within the normal range"; below 95%, add the reminder that a single reading is for reference only.
- If that day has no blood oxygen value, hide the whole card — don't leave an empty card.

### Coffee Card

- The title is "Coffee" (not "Caffeine"). In the top right, an animated coffee cup (steam rising, cup gently rocking).
- Shows today's caffeine intake (mg) — today only, no 7-day average. The row label is "Today's caffeine intake: X mg". The Health app records grams; convert here with ×1000 to display mg. Days with no record show "No data yet" — that is not zero intake.
- Coffee type is switched with plain-text pills (Espresso / Americano / Cold Brew / Latte/Cappuccino / Instant / Decaf — no cup icons), defaulting to Americano; tap to switch. The sync data has no coffee type field — type is chosen manually, so never claim it comes from the data.
- Choosing Latte/Cappuccino reveals a sugar selector (No sugar / Less sugar / Half sugar / Full sugar, default No sugar), with sugar shown in grams and reference values (No sugar 0 g / Less sugar ~5 g / Half sugar ~10 g / Full sugar ~15 g).
- Below is a short, rounded-corner "Caffeine metabolism" chart: rounded capsule bars, brown gradient (light at the bottom, dark at the top), bar heights scaled to the "current" relative level. The chart is anchored to the user's chosen intake time: the x-axis shows a 6-hour window (intake time / intake + 3 hours / intake + 6 hours, e.g. 8:00 → 8:00 / 11:00 / 14:00); the intake time picker has hours and minutes (minutes in 5-minute steps), and changing the intake time moves the axis, bars, and half-life marker together. The half-life point (intake + 5 hours) is marked with a dashed line and a visible text label giving the real clock time, e.g. "13:00 half-life point · down to about half (half-life ≈ 5 hours)". The whole chart is labeled "Estimate".
- When Latte/Cappuccino is chosen with sugar, a caramel-amber sugar bar appears next to each brown coffee bar, and the legend gains a "Sugar level" entry. Sugar peaks about 45 minutes after intake and fades faster than caffeine; the sugar curve follows the sugar amount: peak ratios of about 0.6 for less sugar / 0.8 for half sugar / 1.0 for full sugar, and sugar half-lives of about 1.5 hours for less sugar / 2 hours for half sugar / 2.5 hours for full sugar (full sugar lasts longest). The first sugar bar shows the level at t=0, the moment of intake (0.25× the peak), sitting on the shared baseline.
- The medical reference text at the bottom of the card (Simplified Chinese in the original) is merged into a single paragraph with no line breaks: Medical reference / Metabolic enzyme CYP1A2 / Caffeine is mainly metabolized by the liver enzyme CYP1A2, with a half-life of about 5 hours (4–6h). Genetics, smoking, and oral contraceptives can significantly affect metabolic speed — slow metabolizers feel caffeine's effects for longer. Caffeine's half-life is about 5 hours, and intake within 6 hours of bedtime may affect sleep quality. The FDA recommends adults consume no more than 400mg of caffeine per day. No period at the end.
- The science (verified — do not get it backwards): caffeine's half-life of about 5 hours is the same for every coffee type — it depends on the individual's CYP1A2 metabolism. What differs is the dose (a single espresso ≈ 63 mg, a double Americano ≈ 126 mg, cold brew ≈ 200 mg), so espresso clears fastest and cold brew lasts longest. 5 hours is the half-life (the time to halve), not full clearance — dropping below 5% takes about 4.3 half-lives, about 22 hours.

### Sleep Card

- [Decided 2026-12-06 — Apple sleep card] The Sleep card follows Apple Health's new sleep card: the ring on the right shows the watch sleep score (Apple-style segmented ring, number in the center) — never sleep efficiency.
- The large headline shows the score label (e.g. "Moderate score", "High score"); the line below it shows the daily sleep total including naps (for example, 8h 23m), with one line under it: "Includes nap 2h 21m · Main sleep 6h 2m" — the only nap explanation in the card.
- Daily sleep total = main overnight stage total + naps/unspecified-asleep sessions ending that day (sleep_asleep_unspecified), matching Apple Health. Show number of awakenings and main-sleep stage durations: awake, REM, core, and deep; below the stage rows write only "Nap not staged". Next to the sleep-stage list, show one stacked color bar split by each stage's share of total stage time. Current Apple Health sync provides stage total durations only, not per-segment start/end times, so do not draw or invent an overnight stage timeline; only show a timeline if real segment times are actually synced. Stage durations (excluding awake time) must add up to the main sleep duration.
- Do not put a 7-day-average line near the top; the 7-day comparison appears once in the bottom conclusion. When the total is more than 15 minutes shorter than the 7-day average, the bottom conclusion says roughly how much shorter it was; high efficiency only means almost all time in bed was spent asleep — sleeping deeply is not the same as sleeping enough. A short night must never look like a perfect score.
- The bottom conclusion keeps only the 7-day comparison and recommended-range context; it must not repeat the score, score label, total duration, or nap explanation already shown at the top. Never conclude from efficiency alone: high efficiency does not mean a high score.
- On nap days the bottom conclusion explains the score: score excludes naps, based on main night sleep only, naming short main/deep sleep. Partial-day activity metrics (steps, distance, active energy, exercise, stand) are uniformly Normal/accumulating in comparison analysis. Font tiers uniform (14/13/11); one consistent color per metric everywhere.
- Sleep efficiency (one decimal place: 99.7 is shown as 99.7 — never round it to 100) appears only in small text at the bottom of the card (for example, "Sleep efficiency 96.0%"); the sleep-efficiency item in the per-item comparison stays unchanged.

---

## Water Card: Dynamic Cups (Final Version)

This is the final version after several rounds of adjustments on 2026-12-05, replacing all earlier cup designs (a single large cup and the 2×2 layout are both retired).

- **Goal:** 4,000 mL per day. The card reads "Actual / 4,000 mL".
- **One cup = 1 liter:** 4 cups are shown by default. Each cup fills according to its own liter of progress:
  - 550 mL → cup 1 half full, the rest empty
  - 2,500 mL → cups 1–2 full, cup 3 half full
  - 4,500 mL → 5 cups shown, cups 1–4 full, cup 5 half full
  - 5,200 mL → 6 cups shown, cups 1–5 full, cup 6 at 200 mL
- **Cups are added automatically above 4 liters:** cup count = `max(4, ceil(today's mL ÷ 1000))`. Below that, 4 cups are shown as normal.
- **The water moves:** only cups with water have a water surface made of two layers of waves, flowing slowly left and right (one layer left, one layer right, at different speeds), like water gently sloshing. **Empty cups stay still.** When the system has "Reduce Motion" turned on, the waves stop.
- **Water color:** blue `#2196F3`.
- **In a single row:** all cups sit in one horizontal row — no wrapping, no 2×2. When there are more cups, **all cups shrink together automatically** so the row still fits on a phone; with fewer cups they return to normal size.
- **Layout:** side by side, not stacked. Text on the left (title, today's intake, "Actual / 4,000 mL"), the full row of cups on the right; the cups are reasonably large and vertically centered in the upper half of the card, not stuck to the top.
- **The bottom note spans the whole card:** notes like "7-day average" and "The day isn't over yet — water intake will keep rising." move to the bottom of the card, spanning its full width, with a divider line above them — don't squeeze them into the narrow left column where they wrap.
- After switching dates or refreshing, each cup's water level slides smoothly to its new height.
- [Decided 2026-12-06] The conclusion may only describe water intake itself (today's amount, the target, the 7-day average). Never claim a body metric that isn't measured — e.g. never write "body water content".
- [Decided 2026-12-06] When intake passes the 4,000 mL target, add one line to the conclusion: "X mL over target" (X = today's mL − 4,000, rounded). When under the target, write "X mL to target".

Cup fill calculation:

```
function cupFills(waterMl: number) {
  const cups = Math.max(4, Math.ceil(waterMl / 1000));
  return Array.from({ length: cups }, (_, i) =>
    Math.min(1, Math.max(0, (waterMl - i * 1000) / 1000)),
  ); // 每项 0–1：0 = 空杯（不动），>0 = 按比例装水（波浪动）
}
```

---

## Comparison Analysis

### Overall Conclusion First

The first sentence must answer: is there anything that needs special attention, and is everything within its normal or stable range? Judge using the user's own averages and the fluctuation range over this period — don't apply someone else's standards. A one-off deviation that has already recovered just gets a "Watch" note; only a sustained multi-day decline in the same direction gets escalated. This is general health reference only — no diagnoses, no treatment or medication advice; if the user feels unwell, remind them to see a doctor.

The conclusion should also cover: what's going well (e.g. exercise time and Active Energy hitting their goals), the last 7 days of exercise (how many sessions and total duration), and a note on metrics with too few records (e.g. blood glucose).

### Per-Item Analysis

Every item needs: today's value, the difference from the 7-day average, the trend of the last week versus the week before, and a status flag (Normal or Watch), written in plain language.

The item list: resting heart rate, average heart rate, walking heart rate, heart rate range, heart rate variability (HRV), sleep duration, sleep efficiency, deep sleep, blood oxygen, respiratory rate, blood pressure, blood glucose, steps, Active Energy, exercise time, stand time, walking distance, VO2 max, sleep wrist temperature, workout records, water intake, caffeine.

Watch-flag rules for the two new items: water intake clearly below the user's own 7-day average gets "Watch"; caffeine at 400 mg gets "Watch".

- [Decided 2026-12-06] The dot before each item name uses that metric's own color (see the color table), matching the color of its small bar chart below — e.g. resting heart rate Rose #FF2D55, average heart rate Blue #0A84FF, walking heart rate Orange #F97316. The dot is never a status color. Status is shown only by the "Normal / Watch" label — never by the dot color.
- [Decided 2026-12-06] When today's value equals the 7-day average, write "Same as the 7-day average" — never "0 lower/higher than average".

Under each item, a small bar chart: the last 14 days, with the selected day highlighted and a dashed line for the 7-day average. Chart and text are computed from the same saved data, so the numbers and the chart must never disagree. Special shapes: heart rate range draws a range bar from low to high; blood pressure draws systolic; workout records draw daily exercise minutes; VO2 max draws the last 10 recorded values. Items with too few data points (fewer than 3; VO2 max fewer than 2) get no chart — don't draw a fake chart. Metrics with a very narrow value range (wrist temperature, blood oxygen, respiratory rate) need an expanded y-axis, or the bars won't show any difference.

---

## Daily Comparison Charts and Trend Charts

Four chart groups: resting heart rate, heart rate variability (HRV), main sleep, walking heart rate. Each is a daily bar chart of the last 30 days, with a dashed reference line for the whole-period daily average; tapping a day shows its date and value.

Bar color rules: normal days use the metric's own color; larger deviations use orange, very large deviations use red. Thresholds: resting heart rate more than 5 bpm above average → orange, more than 8 → red; HRV below 75% of average → orange, below 62% → red; main sleep under 5 hours → orange, under 4 hours → red; walking heart rate more than 8 bpm above average → orange, more than 12 → red.

Days with incomplete sleep data (watch charging, or a system update with the watch unworn all night, and the like) get gray bars, are excluded from the average, and must never be marked as abnormal or short sleep.

Under each chart group, a plain-language reading plus one fixed "How to read this" line. The reading must cover: the range and average over this period, the most recent day's value, how many days deviated, which day deviated most and by how much, and whether the last week improved or worsened versus before. Direction is judged by what's good for the metric: lower is better for resting heart rate and walking heart rate; higher is better for HRV and sleep. The explanation for deviations should include one line on common causes — e.g. an occasional one- or two-day deviation is usually poor sleep or tiredness and comes back in a day or two; only sustained multi-day deviation needs attention — and any known cause (e.g. long-distance walking training those days) should be noted alongside. "How to read this" uses one sentence to explain what the metric is and what high and low values each mean.

Emphasis in the reading text:

- The key numbers are bold: range, average, most recent day's value, last week's average.
- Problem areas are colored, matching the bars: the number of deviating days, the most deviating day and its value use that day's orange or red; when the most recent day itself deviates, its value is colored the same.
- Colors must be text colors that adapt to light/dark mode (light mode orange `#B45309`, red `#D70015`; dark mode orange `#FBBF24`, red `#FF453A`) so they stay readable in both modes. The "How to read this" line gets no emphasis.

Trend charts: one bar chart with a switchable metric, covering at least resting heart rate, HRV, sleep, steps, exercise time, and Active Energy — switching changes the chart and the average together. In the tap tooltip, text color must follow light/dark mode, and the highlight band for the tapped day uses a faint gray — never a glaring white band.

---

## Detailed Daily Reports and History

- One report is saved per day, stored by date, newest first; tapping any day in the history list opens that day's full report.
- A daily report contains: the day's conclusion (whether anything needs attention), the items to watch, a key-metrics grid (including water intake and caffeine), sleep stages, and that day's workout record list.
- A day that isn't over yet is marked as a partial record, and is completed on the second night's refresh — never count a half day as a full day in averages.

---

## Data Definitions (Fixed — Do Not Change)

- **Main sleep and daily total:** main sleep is the longest segment ending that morning, dated to that morning; stages and score use main sleep only. The daily total additionally includes naps/unspecified-asleep sessions ending that day, stored separately as sleepNapHours.
- **Sleep efficiency:** calculated from stage durations, stored as the raw value, displayed to one decimal place.
- **Stand hours:** never substitute the day's total stand minutes. Check hour by hour — any hour with stand minutes ≥ 1 counts as 1 stand hour; count the whole day this way.
- **Blood glucose:** store the daily average, not the fasting value, and label it clearly.
- **Averages are calculated from full days only;** partial-record days and data-gap days are excluded.
- **Data gaps** must be flagged separately with a one-line reason (e.g. watch charging, system update with watch unworn). On days when sync was interrupted, the report must state that it is a sync gap — don't read it as no activity, and never pass an old chart off as a new one; when there is no new complete data for the day, send just one short note explaining the data hasn't synced yet.

---

## How to Handle Missing Data

Core principle: **only show an abnormal flag when there is actually a problem; when there is no data and the feature is inherently "alerts only when something is wrong", mark it Normal.** Never invent a value.

- **Sleep apnea: mark Normal.** This is an alert-only feature — it only appears when a problem is found. If the watch has never sent a notification, that is the normal state, not a daily measured value. Example copy: "Normal — no sleep apnea notification received (alerts on). This means 'no alert received', not a daily measurement." Don't turn it into a trend chart or a daily average, and don't write "Not synced yet / No data yet" in a way that makes it look like something is wrong.
  - Background: on some users' phones the Health app shows a level for this item, but Muse's sync fields may not include it, and the Health app has no matching authorization switch for it — that's sync not supporting it, not a permission left off. Once sync really carries this field, include it in trend analysis.
- **Irregular rhythm notifications:** a record is only created when the watch detects one. No record means no alert has ever fired — that is the normal state; don't treat it as missing data. Note: in the Health app, AFib history and irregular rhythm notifications can only have one enabled at a time — turning on AFib history automatically turns off irregular rhythm notifications.
- **AFib burden:** decide based on the user's own situation. If they don't have AFib and AFib history isn't on, don't show this item at all, and don't list it under "No data yet". Only include it when AFib history is on.
- **Blood lipids: remove entirely — do not display.** A watch can't measure blood lipids; only a lab blood test can, so there is no daily continuous data — keeping it would only make people think a measurement was missed. It must not appear in the home cards, the per-item comparison, the daily report metrics grid, or the "No data yet" list. Note: this only removes the page display — don't delete lab values already in the Health app. If the user has a manually entered value from a lab report, show it only as that one lab result, with its date — never as a daily trend.
- **Other metrics with no data:** list them together at the end of the comparison analysis under "Metrics with no data yet", labeled honestly, with no invented values.
- **Missing water / caffeine records:** days with no record show "No data yet" — never treat them as zero: no 0-height bars, don't count them in averages, don't flag them as abnormal. While the day is still in progress, note "in progress / for reference only" next to the value.

---

## Update Mechanisms: Manual, Auto on Open, Nightly

These three mechanisms — manual, auto on open, and nightly — are the final version fixed on 2026-12-04 / 12-05, and all three are required (manual is split into two numbered points below: polling, and the 7-day scope with separate dedupe keys):

1. **Manual update = poll until the new data arrives.** A background refresh is an async task that takes 1–3 minutes. When "Update" is tapped, record the current `lastUpdated` as the baseline, then re-fetch every 15 seconds for up to 5 minutes; as soon as `lastUpdated` changes, stop polling, show the new numbers automatically, and change the note to "Update complete — the latest data is below." On timeout, show "The update is still running in the background — reopen the page later to see the latest data", and never spin forever. While polling, the button reads "Updating…" and is disabled.
2. **Manual update only fetches the last 7 days, with its own dedupe key.** Manual refresh passes `days: 7`; the nightly job covers 21 days; `wide: true` is the first-time full backfill. The three `dedupeKey` values must be separate (`refresh-quick-7` / `refresh-nightly` / `refresh-wide`) — otherwise a manual tap gets merged into a nightly job that is running (or stuck), and the numbers never change.
3. **Auto-refresh on open.** After the page loads, check `lastUpdated`: if it is more than 30 minutes old, automatically trigger one fast refresh identical to the manual button. Use a ref to guarantee at most one auto-trigger per open; don't trigger while a refresh is running, when there is no data yet, or when the data is under 30 minutes old.
4. **Nightly scheduled update.** Create an automatic task every night at 21:30 (the user's local time zone) that calls the Space's refresh action. Each refresh re-fetches the last 21 days (the nightly scope), overwriting saved reports by date without deleting older history; the first backfill uses a larger window, from the earliest synced day through today. When refreshing, carry the known data-gap reasons along — don't re-flag them as abnormal.

---

## Color Table: One Color Family per Metric

Hard rule: in the per-item comparison, each metric gets one color, and **neither the color value nor the color family may repeat** — two colors in the same family that differ only in shade count as a repeat. The reason: bars for past dates are rendered at 45% opacity, and similar colors become indistinguishable once faded. Whenever any metric's color changes, check the whole table for collisions. Summary cards, trend charts, and the per-item comparison share the same `COLORS` set — change one place, and all three change together.

| Metric | Color | Family |
| --- | --- | --- |
| Resting heart rate | `#FF2D55` | Rose |
| Average heart rate | `#0A84FF` | Blue |
| Walking heart rate | `#F97316` | Orange |
| Heart rate range | `#7C3AED` | Violet |
| Heart rate variability (HRV) | `#00A89E` | Teal |
| Sleep duration | `#5856D6` | Indigo |
| Sleep efficiency | `#BF5AF2` | Magenta-purple |
| Deep sleep | `#0F4C5C` | Dark teal |
| Blood oxygen | `#32ADE6` | Sky blue |
| Respiratory rate | `#00C7BE` | Mint teal |
| Blood pressure | `#D70015` | Deep red |
| Blood glucose | `#D97706` | Amber |
| Steps | `#FF9500` | Orange-yellow |
| Active Energy | `#FA114F` | Fuchsia |
| Exercise time | `#34C759` | Green |
| Stand time | `#0EA5C6` | Cyan-blue |
| Walking distance | `#8D6E63` | Brown |
| VO2 max | `#8BC34A` | Yellow-green |
| Sleep wrist temperature | `#FFD60A` | Yellow |
| Water intake | `#2196F3` | Blue (the cup water uses this blue too) |
| Caffeine | `#6F4C5C` | Coffee brown |

Linked change to watch: once average heart rate takes blue `#0A84FF`, deep sleep can't use blue too, so deep sleep uses dark teal `#0F4C5C`. The segment colors for "awake" periods in the summary-area sleep card are not metric bar colors, aren't in this table, and must not be changed for dedup purposes.

---

## Light Music: Tap Anywhere to Start Playing

- The player has three relaxing light-music tracks built in (example track names: Morning Light, Night Calm, Forest Breeze), with play, pause, previous, next, a track list, and volume, plus a clear "Close music" button: one tap stops playback and collapses the player, leaving a small note button to reopen it anytime.
- **Random first track:** each open picks a random track to start, avoiding the last track listened to last time (remembered on the device) — never the same track every time.
- **Tap anywhere to start (final version):** the iPhone browser won't let audio play before the user has interacted with the page, and no code can work around that. The final approach: try playing on open; if it fails, wait for the user to tap anywhere on the page (anywhere works) — one tap starts playback. Don't show a prominent prompt bar (there used to be a "Tap here to start the light music" bar that often couldn't be swiped away — it has been removed entirely). The bottom player bar (play/pause, previous/next, close) auto-hides on scroll down (see the rules below) and slides back on scroll up.
  - Key implementation point: listen for `click` / `pointerdown` and similar tap gestures to trigger playback. Don't start on swipe — swipe-to-start doesn't work in the Muse iOS in-app browser (the native scroll layer swallows the swipe gesture, so playback never triggers). This was verified three times on a real device; it's not a stale build.
  - Playback state only counts as "playing" once sound has actually started — never pretend to be playing. Don't promise sound with zero interaction.
- After the user manually pauses or closes, don't auto-resume for the rest of that browsing session (tapping again doesn't restart it either).
- [Decided 2026-12-06] Leave bottom padding equal to the player bar's height plus 16 px, so the last card can scroll fully clear of the player bar.
- [Decided 2026-12-06] The player bar auto-hides on scroll down: after scrolling down about 60 px it slides away, and slides back when scrolling up. While hidden, a small floating note button stays at the bottom-right; while playing, it carries a small dot at its top-right corner; tap it to restore the full bar.
- [Decided 2026-12-06] After the user taps the close button to stop playback and collapse to the note button, the bar does not reappear on its own — only tapping the note button restores it.
- [Decided 2026-12-06] The player subtitle is fixed as "Light music · Calm · Sleep aid" — no dynamic suffix such as "Now playing…", so it always fits on one line without truncation. Playing state is shown by the play/pause button, never by subtitle text.
- [Decided 2026-12-06] Verify on a real device: hides on scroll down, returns on scroll up, note button tappable. If scroll listening does not fire in the in-app browser, fall back to bottom padding plus a collapse button.
- [Decided 2026-12-06] The player bar must never cover a card title or body text at any scroll position.

---

## Appearance, Titles, and Motion

- Overall, the new Health app style: grouped cards, big numbers, rings, and bar charts, looking good in both light and dark mode.
- Contrast is a hard rule: light backgrounds must pair with dark text; solid colored backgrounds must use a darkened color with white text (e.g. solid teal uses `#0F766E`, not bright teal with white text); status labels, conclusion dots, and chart tooltip text must all switch to the readable set for the current light/dark mode.
- Card titles are bold and use the primary text color (see the hard rule for titles in the summary area).
- Motion list: the heart beats to the day's heart rate, the blood pressure gauge needle sways, the blood glucose droplet floats, the blood oxygen wind lines drift, the water cup surfaces ripple. When the system has "Reduce Motion" turned on, all of it stops.

### Font Sizes and Weights (Finalized 2026-12-06)

- Three size tiers: body text 14px; secondary labels 13px; tertiary notes 11px (11px must be visibly a tier smaller than 13px, so the hierarchy is clear; don't set tertiary notes to 14px or the whole page looks oversized).
- Weights are uniform per size — never mix within a tier: 15px and 17px titles are all bold; 30px large values are all semibold; 14px small titles are all bold; 13px pills are all medium weight; summary-card large values at 24px are all bold. Summary-card titles are all bold, in the primary text color (see the hard rule for titles in the summary area).
- Drop the trailing period from the end of every note (only the final one; keep internal punctuation). The nightly auto-refresh must follow the same rule when generating new reports.

---

## Core Code Snippets

The snippets below are the key logic of the final version, located in `client/src/App.tsx` and `server/src/actions.ts`. Merge them into your own Space as written.

### Shared Color Constants

```
const COLORS = {
  resting: "#FF2D55",      // Resting heart rate, Rose
  hrAvg: "#0A84FF",        // Average heart rate, Blue
  walking: "#F97316",      // Walking heart rate, Orange
  hrRange: "#7C3AED",      // Heart rate range, Violet
  hrv: "#00A89E",          // HRV, Teal
  sleep: "#5856D6",        // Sleep duration, Indigo
  sleepEff: "#BF5AF2",     // Sleep efficiency, Magenta-purple
  deepSleep: "#0F4C5C",    // Deep sleep, Dark teal
  spo2: "#32ADE6",         // Blood oxygen, Sky blue
  resp: "#00C7BE",         // Respiratory rate, Mint teal
  bp: "#D70015",           // Blood pressure, Deep red
  glucose: "#D97706",      // Blood glucose, Amber
  steps: "#FF9500",        // Steps, Orange-yellow
  activeEnergy: "#FA114F", // Active Energy, Fuchsia
  exercise: "#34C759",     // Exercise time, Green
  stand: "#0EA5C6",        // Stand time, Cyan-blue
  distance: "#8D6E63",     // Walking distance, Brown
  vo2: "#8BC34A",          // VO2 max, Yellow-green
  wristTemp: "#FFD60A",    // Sleep wrist temperature, Yellow
  water: "#2196F3",        // Water intake, Blue
  caffeine: "#6F4C5C",     // Caffeine, Coffee brown
};
// [Fixed 2026-12-06] All 21 colors from the color table are in this object —
// none left in comments. The 9 keys added here (hrRange, sleepEff, deepSleep,
// bp, glucose, activeEnergy, stand, distance, wristTemp) are new names; their
// hex values are exactly the color table's. Rename the keys if your code uses
// other names, but keep the values.
```

### Caffeine / Water Conversion

```
// 咖啡因：同步字段是克，页面统一显示毫克
const caffeineMg = raw.dietary_caffeine_sum == null
  ? null
  : Math.round(raw.dietary_caffeine_sum * 1000);
// 喝水量：同步字段就是毫升；null = 暂无数据，绝不当 0
const waterMl = raw.dietary_water_sum == null
  ? null
  : Math.round(raw.dietary_water_sum);
```

### Manual Update: Poll Until the Update Time Changes

```
const [refreshNote, setRefreshNote] = useState<string | null>(null);
const [refreshWatch, setRefreshWatch] = useState<
  { baseline: string | null; deadline: number } | null
>(null);

const dashboard = useQuery({
  queryKey: ["dashboard"],
  queryFn: () => api.getDashboard({}),
});

const lastUpdated = dashboard.data?.lastUpdated ?? null;

const refresh = useMutation({
  mutationFn: async (opts: { wide: boolean; days?: number }) =>
    await api.refreshReports(opts),

  onSuccess: (res) => {
    if (res.started) {
      setRefreshNote("正在从 Apple Health 更新，通常需要 1–3 分钟；更新完成会自动显示最新数据，不用重新打开页面。");
      setRefreshWatch({ baseline: lastUpdated, deadline: Date.now() + 5 * 60_000 });
    } else {
      setRefreshNote("更新没有启动，请稍后再试。");
    }
  },

  onError: () => setRefreshNote("更新启动失败，请稍后再试。"),
});

useEffect(() => {
  if (!refreshWatch) return;

  const id = window.setInterval(() => {
    if (Date.now() > refreshWatch.deadline) {
      setRefreshWatch(null);
      setRefreshNote("更新还在后台进行中，稍后重新打开页面就能看到最新数据。");
      return;
    }

    void queryClient.invalidateQueries({ queryKey: ["dashboard"] });
  }, 15000);

  return () => window.clearInterval(id);
}, [refreshWatch, queryClient]);

useEffect(() => {
  if (refreshWatch && lastUpdated && lastUpdated !== refreshWatch.baseline) {
    setRefreshWatch(null);
    setRefreshNote("已更新完成，下面就是最新数据。");
  }
}, [refreshWatch, lastUpdated]);

const refreshBusy = refresh.isPending || refreshWatch !== null;
```

Update button (manual refresh fetches only the last 7 days):

```
<button type="button" aria-label="刷新数据" disabled={refreshBusy}
  onClick={() => refresh.mutate({ wide: false, days: 7 })}>
  {refreshBusy ? "更新中…" : "↻ 更新"}
</button>
```

### Auto-Refresh on Open: Trigger Only When Data Is More Than 30 Minutes Old, At Most Once per Open

```
const autoRefreshTried = useRef(false);

useEffect(() => {
  if (autoRefreshTried.current) return;
  if (!dashboard.data || !lastUpdated) return;
  if (refreshBusy) return;

  const ageMs = Date.now() - new Date(lastUpdated).getTime();
  if (!Number.isFinite(ageMs) || ageMs <= 30 * 60_000) return;

  autoRefreshTried.current = true;
  refresh.mutate({ wide: false, days: 7 });
}, [dashboard.data, lastUpdated, refreshBusy, refresh]);
```

### Server: Separate Dedupe Keys for Manual / Nightly / Full Refreshes

```
refreshReports: defineAction({
  description: "Starts a background refresh that re-reads Apple Health and saves daily reports via saveReports. Manual refreshes pass days: 7; the nightly run covers 21 days; wide backfills from the earliest synced date.",
  request: z.object({
    wide: z.boolean().default(false),
    days: z.number().int().min(3).max(60).optional(),
  }),
  response: z.object({
    started: z.boolean(),
    taskId: z.string().nullable(),
    error: z.string().nullable(),
  }),
  async handler(ctx, args) {
    const rangeNote = args.wide
      ? "First-load wide backfill: cover every date from the earliest synced date through today."
      : args.days
        ? `Quick manual refresh: cover only the last ${args.days} days through today.`
        : "Cover the last 21 days through today.";

    // ……中间是给后台任务的取数说明，保持自己空间原有的那一份……
    const result = await ctx.agent.spawnTask(message, {
      expectsAction: "saveReports",
      dedupeKey: args.wide
        ? "refresh-wide"
        : args.days
          ? `refresh-quick-${args.days}`
          : "refresh-nightly",
    });

    if (result.ok) return { started: true, taskId: result.taskId, error: null };
    return { started: false, taskId: null, error: result.error };
  },
}),
```

### Music: Trigger Playback on a Tap Anywhere on the Page

```
// 要点（伪代码）：点页面任意处触发播放；不要用滑动手势（在 Muse iOS 内嵌浏览器里无效）
let musicDismissed = false; // 用户手动暂停/关闭后，本次打开不再自动恢复
function tryStartMusic() {
  if (musicDismissed || audio.playing) return;

  audio.play().catch(() => {
    // 还没互动过就等下一次点击，不要弹提示条
  });
}
window.addEventListener("pointerdown", tryStartMusic);
window.addEventListener("click", tryStartMusic);
```

### Music: Random First Track, Avoiding the Last One

```
// [Added 2026-12-06 — fills the gap: random first track was text-only, no code]
// Pick a random first track, never the track listened to last time.
const TRACKS = ["Morning Light", "Night Calm", "Forest Breeze"]; // use the real built-in track files
const lastTrack = Number(localStorage.getItem("lastTrack") ?? -1);
let firstTrack = Math.floor(Math.random() * TRACKS.length);
if (TRACKS.length > 1) {
  while (firstTrack === lastTrack) firstTrack = Math.floor(Math.random() * TRACKS.length);
}
localStorage.setItem("lastTrack", String(firstTrack));
audio.src = TRACKS[firstTrack]; // set before the first tryStartMusic() call
```

---

## Post-Build Checklist

Check every item after building — if any one is missing, the build isn't done:

- The Space name and page title are both "Health Report", and the order is summary, comparison analysis, daily comparison charts and trend charts, detailed daily reports and history.
- All summary cards are present, **each card title bold and in the primary text color**, clearly distinct from the gray subtitles.
- The Fitness rings target 500 kcal, 30 min, 8 hours; the heart beats to the day's heart rate and states its rhythm.
- The blood pressure needle sways, the blood glucose droplet floats, the blood oxygen wind lines drift — and all stop when Reduce Motion is on.
- Sleep efficiency has one decimal place; short nights carry the "how much less than average" note and the "deep sleep is not enough sleep" explanation.
- Water card: side-by-side layout (text left, cups right), cups in one row, 1 liter per cup, 4 cups by default, auto-add above 4,000 mL, all cups shrink together when there are more; cups with water ripple, empty cups stay still, water is blue `#2196F3`; the bottom note spans the whole card.
- The comparison analysis starts with an overall conclusion, the per-item list is complete (including water intake and caffeine), and every item has a mini chart (items with too few data points honestly have none).
- Per-item colors follow the color table: no repeated color values or families — past-date bars at 45% opacity are still distinguishable by eye, especially the four heart rate items.
- All four daily comparison chart groups are present, with the average dashed line, orange/red thresholds, and gray gaps all correct; the key numbers under the charts are bold and problem areas are colored to match.
- On days with no blood glucose record, the most recent real record is shown with its date; caffeine with no record shows "No data yet", not 0.
- Blood lipids are nowhere; sleep apnea is marked Normal (no notification = normal) without "Not synced yet / No data yet" wording; AFib burden follows the user's own situation. No value was invented.
- Tapping "Update" shows the new numbers within 1–3 minutes without reopening the page, with the "Update complete" note; a manual update still completes on its own while a nightly job is running.
- Opening during the day (data more than 30 minutes old) auto-refreshes once; reopening right after an update does not refresh again.
- Music: tapping anywhere on the page starts playback; random first track, can close, can switch tracks; manual pause/close doesn't auto-resume during that open.
- [Decided 2026-12-06] Sleep card: headline is the score label, ring is the watch sleep score (segmented ring), stage-share bar present with no invented timeline, conclusion explains the score, efficiency only in small text at the bottom.
- [Decided 2026-12-06] Music bar: bottom padding (bar height + 16 px); auto-hides after scrolling down ~60 px and returns on scroll up; floating note button while hidden; subtitle fixed as "Light music · Calm · Sleep aid"; bar never covers a card title or body text.
- [Decided 2026-12-06] Per-item dots use each metric's own color; water conclusion only describes intake; a value equal to the 7-day average reads "Same as the 7-day average".
- [Decided 2026-12-06] COLORS holds all 21 colors; the first track is random and never repeats the last track.
- Light and dark modes have both been checked — no white text on a light background that's hard to read.
- The nightly 21:30 auto-update is set up, and history reports open by day.
