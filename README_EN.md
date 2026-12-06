# Health Report · Open-Source Code Package

> A personal health report Space styled like the new Apple Health app: summary cards with charts and text up front, comparison analysis in the middle, detailed daily reports and history at the back, auto-updated every night, with light music while you browse.
>
> This file is the repository's `README_EN.md` (the Chinese version is `README.md`). Send the full text to your Muse and add one line — "Build me a Space just like this from this open-source code" — and it can build the same Space using your own Apple Health data. No coding knowledge needed.

**Version:** 2026-12-06 Final (all fixes merged; see "Version Notes" at the end)
**Requirements:** iPhone + Apple Watch, with Apple Health already synced to Muse
**Suggested open-source license:** MIT (free to use, modify, and redistribute; keep the original author notice)

---

## Contents

1. [Features at a Glance](#features-at-a-glance)
2. [Interface Preview](#interface-preview)
3. [Suggested Repository Structure](#suggested-repository-structure)
4. [Quick Start: One Line for Muse](#quick-start-one-line-for-muse)
5. [Prerequisites and Data Sources](#prerequisites-and-data-sources)
6. [Page Order](#page-order)
7. [Summary Area](#summary-area)
8. [Water Card: Dynamic Cups (Final Version)](#water-card-dynamic-cups-final-version)
9. [Comparison Analysis](#comparison-analysis)
10. [Daily Comparison Charts and Trend Charts](#daily-comparison-charts-and-trend-charts)
11. [Detailed Daily Reports and History](#detailed-daily-reports-and-history)
12. [Data Definitions (Fixed — Do Not Change)](#data-definitions-fixed--do-not-change)
13. [How to Handle Missing Data](#how-to-handle-missing-data)
14. [Update Mechanisms: Manual, Auto on Open, Nightly](#update-mechanisms-manual-auto-on-open-nightly)
15. [Color Table: One Color Family per Metric](#color-table-one-color-family-per-metric)
16. [Light Music: Tap Anywhere to Start Playing](#light-music-tap-anywhere-to-start-playing)
17. [Appearance, Titles, and Motion](#appearance-titles-and-motion)
18. [Core Code Snippets](#core-code-snippets)
19. [Post-Build Checklist](#post-build-checklist)
20. [How to Publish to a Repository](#how-to-publish-to-a-repository)
21. [Privacy](#privacy)
22. [Version Notes](#version-notes)

---

## Features at a Glance

- **Summary cards:** Fitness, heart rate, blood pressure, blood glucose, water, caffeine, blood oxygen, sleep
- **Comparison analysis:** one overall conclusion first, then per-item comparison (today's value, 7-day average, weekly trend, Normal/Watch flag), each item with a 14-day mini bar chart
- **Daily comparison charts:** resting heart rate, HRV, main sleep, walking heart rate — last 30 days, with an average dashed line and orange/red deviation markers
- **Trend charts:** bar charts with a switchable metric
- **Detailed daily reports + history:** one report saved per day; tap any day to read that day's full report
- **Light music:** tap anywhere on the page to start playing; random first track; pause, close, and switch tracks
- **Auto-update:** nightly refresh at 21:30; auto-refresh on open when data is more than 30 minutes old; a manual "Update" button at the top
- **Honest labeling:** missing data is honestly labeled "No data yet" or Normal — never invent a value, never pass an old record off as today's

## Interface Preview

All images below use synthetic demo data and contain no one's real health records or real dates.

| Summary (demo data) | Comparison analysis (demo data) |
|---|---|
| ![Health Report summary interface, demo data](screenshots/summary.svg) | ![Health Report comparison analysis interface, demo data](screenshots/comparison.svg) |
| **Daily comparison charts (demo data)** | **Detailed daily report (demo data)** |
| ![Health Report daily comparison charts interface, demo data](screenshots/charts.svg) | ![Health Report detailed daily report interface, demo data](screenshots/daily-report.svg) |

Full-page preview (synthetic demo data): [screenshots/fullpage.svg](screenshots/fullpage.svg)

---

## Suggested Repository Structure

When publishing to GitHub / Gitee or a similar repository, use this structure so people can understand it at a glance:

```text
health-report-space/
├── README.md            # Chinese version: full build instructions + core code
├── README_EN.md         # This file: English version of the same instructions
├── LICENSE              # Full MIT license text
├── prompts/
│   └── build-prompt.md  # English build prompt (sections 4–18), handy to copy to Muse
└── screenshots/         # Interface preview (summary.svg, comparison.svg, charts.svg, daily-report.svg; all synthetic demo data)
```

The English build prompt is at [prompts/build-prompt.md](prompts/build-prompt.md); the Chinese README is [README.md](README.md).

This package contains no one's real health data, email address, or account. Every value is read live from the user's own Apple Health.

## Quick Start: One Line for Muse

> Build me a "Health Report" Space just like this from this open-source code, using data from my own Apple Health.

If you only want to change one part, send Muse just the relevant section and say which item to change, for example:

> Following "Water Card: Dynamic Cups" in these instructions, change my water card to dynamic cups.

## Prerequisites and Data Sources

- The user has an iPhone and an Apple Watch, and their health data is already synced to Muse (Apple Health connected). Before building, confirm the sync is live and can return recent daily metrics, sleep records, and workout records. If it can't, fix the connection first — don't build an empty shell.
- Every value must come from real data actually returned by Apple Health. No inventing, filling in, or estimating.
- Data is read via background tasks: only background tasks can run health data queries. After querying, save the results into the Space's own database; the frontend only reads saved report rows. Never let the frontend page read health data directly.
- Use the user's local time zone; all dates are local dates.
- Verified water / caffeine fields:

| Displayed as | Sync field | Unit conversion |
|---|---|---|
| Water intake | `dietary_water_sum` | Already in mL — display as is |
| Caffeine | `dietary_caffeine_sum` | In grams; display in mg: grams × 1000, rounded |

## Page Order

The Space always reads top to bottom in this fixed order — do not rearrange:

1. Top: the summary area with charts and text (the big cards, see next section)
2. Middle: comparison analysis (overall conclusion first, then per-item analysis)
3. Daily comparison charts (four chart groups) and trend charts
4. Bottom: detailed daily reports and history sorted by date — tap any day to read that day's full report
5. The light music player stays on the page throughout, playing in the background while you read reports

There must be a manual "Refresh data" button at the top, running through the same refresh pipeline as auto-updates. On first open, when there is no report yet, offer a "Generate my first report" entry point and run one full backfill, generating history from the earliest synced day through today.

---

## Summary Area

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
- The medical reference text at the bottom of the card is merged into a single paragraph with no line breaks: Medical reference / Metabolic enzyme CYP1A2 / Caffeine is mainly metabolized by the liver enzyme CYP1A2, with a half-life of about 5 hours (4–6h). Genetics, smoking, and oral contraceptives can significantly affect metabolic speed — slow metabolizers feel caffeine's effects for longer. Caffeine's half-life is about 5 hours, and intake within 6 hours of bedtime may affect sleep quality. The FDA recommends adults consume no more than 400mg of caffeine per day. No period at the end.
- The science (verified — do not get it backwards): caffeine's half-life of about 5 hours is the same for every coffee type — it depends on the individual's CYP1A2 metabolism. What differs is the dose (a single espresso ≈ 63 mg, a double Americano ≈ 126 mg, cold brew ≈ 200 mg), so espresso clears fastest and cold brew lasts longest. 5 hours is the half-life (the time to halve), not full clearance — dropping below 5% takes about 4.3 half-lives, about 22 hours.

### Sleep Card

- Daily sleep total = main overnight stage total + naps/unspecified-asleep sessions ending that day (sleep_asleep_unspecified), matching Apple Health's daily duration. One line under the duration states "Includes nap X · Main sleep Y" — the only nap explanation in the card. Stage rows (awake, REM, core, deep) remain main sleep only, with just "Nap not staged" below them; the bottom conclusion does not repeat the nap, score, or total. Sync provides stage totals only, not per-segment times, so do not draw or invent an overnight stage timeline.
- The ring on the right is an Apple-style segmented ring showing the synced watch sleep score, with the number in the center; the large headline is the score label (for example, "Moderate score"), with the daily total including naps below. On days with no score, show no ring; never substitute sleep efficiency.
- On nap days the bottom conclusion explains the score: the score excludes naps and is based on main night sleep only, naming short main/deep sleep when relevant, so a total in the 7–9h range can still score moderate. In comparison analysis, partial-day steps, walking distance, active energy, exercise and stand time are uniformly Normal/accumulating, never flagged for low cumulative progress; completed-day thresholds are unchanged. Font tiers are uniform (body 14, secondary 13, notes 11) and each metric uses one consistent color across summary, comparison, charts and detail.
- Sleep efficiency keeps one decimal place (99.7 is shown as 99.7 — never round it to 100) and appears only as small text at the card bottom; the per-item sleep-efficiency comparison stays unchanged.
- Do not put a 7-day-average line near the top of the card; the 7-day comparison appears once, in the bottom conclusion. The bottom conclusion explains the score using duration and the 7-day average, not efficiency alone, without repeating the score or total already shown above; high efficiency only means almost all time in bed was spent asleep — sleeping deeply is not the same as sleeping enough.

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
- The conclusion describes water intake only, never an unmeasured body metric; above 4,000 mL write "X mL over target", below target write "X mL to target" (X rounded).
- After switching dates or refreshing, each cup's water level slides smoothly to its new height.

Cup fill calculation:

```ts
function cupFills(waterMl: number) {
  const cups = Math.max(4, Math.ceil(waterMl / 1000));
  return Array.from({ length: cups }, (_, i) =>
    Math.min(1, Math.max(0, (waterMl - i * 1000) / 1000)),
  ); // each item 0–1: 0 = empty cup (still), >0 = filled by proportion (waves move)
}
```

---

## Comparison Analysis

### Overall Conclusion First

The first sentence must answer: is there anything that needs special attention, and is everything within its normal or stable range? Judge using the user's own averages and the fluctuation range over this period — don't apply someone else's standards. A one-off deviation that has already recovered just gets a "Watch" note; only a sustained multi-day decline in the same direction gets escalated. This is general health reference only — no diagnoses, no treatment or medication advice; if the user feels unwell, remind them to see a doctor.

The conclusion should also cover: what's going well (e.g. exercise time and Active Energy hitting their goals), the last 7 days of exercise (how many sessions and total duration), and a note on metrics with too few records (e.g. blood glucose).

### Per-Item Analysis

Every item needs: today's value, the difference from the 7-day average, the trend of the last week versus the week before, and a status flag (Normal or Watch), written in plain language. The dot before each item name uses that metric's own color, matching its mini chart; status is shown only by the Normal/Watch label. When today's value equals the 7-day average at display precision, write "Same as the 7-day average", never "0 lower" or "0 higher".

The item list: resting heart rate, average heart rate, walking heart rate, heart rate range, heart rate variability (HRV), sleep duration, sleep efficiency, deep sleep, blood oxygen, respiratory rate, blood pressure, blood glucose, steps, Active Energy, exercise time, stand time, walking distance, VO2 max, sleep wrist temperature, workout records, water intake, caffeine.

Watch-flag rules for the two new items: water intake clearly below the user's own 7-day average gets "Watch"; caffeine at 400 mg gets "Watch".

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

## Detailed Daily Reports and History

- One report is saved per day, stored by date, newest first; tapping any day in the history list opens that day's full report.
- A daily report contains: the day's conclusion (whether anything needs attention), the items to watch, a key-metrics grid (including water intake and caffeine), sleep stages, and that day's workout record list.
- A day that isn't over yet is marked as a partial record, and is completed on the second night's refresh — never count a half day as a full day in averages.

## Data Definitions (Fixed — Do Not Change)

- **Main sleep and daily total:** one night can have several sleep records. Main sleep is the longest segment that ends on that morning, dated to that morning; stages and score use main sleep only. The daily sleep total additionally includes naps/unspecified-asleep sessions ending that day, stored separately as sleepNapHours and labelled as including a nap.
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

## Update Mechanisms: Manual, Auto on Open, Nightly

These three mechanisms are the final version fixed on 2026-12-04 / 12-05, and all three are required:

1. **Manual update = poll until the new data arrives.** A background refresh is an async task that takes 1–3 minutes. When "Update" is tapped, record the current `lastUpdated` as the baseline, then re-fetch every 15 seconds for up to 5 minutes; as soon as `lastUpdated` changes, stop polling, show the new numbers automatically, and change the note to "Update complete — the latest data is below." On timeout, show "The update is still running in the background — reopen the page later to see the latest data", and never spin forever. While polling, the button reads "Updating…" and is disabled.
2. **Manual update only fetches the last 7 days, with its own dedupe key.** Manual refresh passes `days: 7`; the nightly job covers 21 days; `wide: true` is the first-time full backfill. The three `dedupeKey` values must be separate (`refresh-quick-7` / `refresh-nightly` / `refresh-wide`) — otherwise a manual tap gets merged into a nightly job that is running (or stuck), and the numbers never change.
3. **Auto-refresh on open.** After the page loads, check `lastUpdated`: if it is more than 30 minutes old, automatically trigger one fast refresh identical to the manual button. Use a ref to guarantee at most one auto-trigger per open; don't trigger while a refresh is running, when there is no data yet, or when the data is under 30 minutes old.
4. **Nightly scheduled update.** Create an automatic task every night at 21:30 (the user's local time zone) that calls the Space's refresh action. Each refresh re-fetches the last 21 days (the nightly scope), overwriting saved reports by date without deleting older history; the first backfill uses a larger window, from the earliest synced day through today. When refreshing, carry the known data-gap reasons along — don't re-flag them as abnormal.

---

## Color Table: One Color Family per Metric

Hard rule: in the per-item comparison, each metric gets one color, and **neither the color value nor the color family may repeat** — two colors in the same family that differ only in shade count as a repeat. The reason: bars for past dates are rendered at 45% opacity, and similar colors become indistinguishable once faded. Whenever any metric's color changes, check the whole table for collisions. Summary cards, trend charts, and the per-item comparison share the same `COLORS` set — change one place, and all three change together.

| Metric | Color | Family |
|---|---|---|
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

## Light Music: Tap Anywhere to Start Playing

- The player has three relaxing light-music tracks built in (example track names: Morning Light, Night Calm, Forest Breeze), with play, pause, previous, next, a track list, and volume, plus a clear "Close music" button: one tap stops playback and collapses the player, leaving a small note button to reopen it anytime.
- **Random first track:** each open picks a random track to start, avoiding the last track listened to last time (remembered on the device) — never the same track every time.
- **Tap anywhere to start (final version):** the iPhone browser won't let audio play before the user has interacted with the page, and no code can work around that. The final approach: try playing on open; if it fails, wait for the user to tap anywhere on the page (anywhere works) — one tap starts playback. Don't show a prominent prompt bar (there used to be a "Tap here to start the light music" bar that often couldn't be swiped away — it has been removed entirely). The bottom player bar (play/pause, previous/next, close) stays in place.
  - Key implementation point: listen for `click` / `pointerdown` and similar tap gestures to trigger playback. Don't start on swipe — swipe-to-start doesn't work in the Muse iOS in-app browser (the native scroll layer swallows the swipe gesture, so playback never triggers). This was verified three times on a real device; it's not a stale build.
  - Playback state only counts as "playing" once sound has actually started — never pretend to be playing. Don't promise sound with zero interaction.
- After the user manually pauses or closes, don't auto-resume for the rest of that browsing session (tapping again doesn't restart it either).
- Leave bottom padding equal to the player bar height + 16 px so the last card can scroll fully clear. The player bar auto-hides after scrolling down about 60 px and slides back on scroll up; while hidden, a small floating note button stays at the bottom-right, with a small dot while playing and no dot when paused or closed. After manual close, scrolling does not restore the bar; only tapping the note button does.
- The player subtitle is fixed as "Light music · Calm · Sleep aid", with no dynamic suffix.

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

```ts
const COLORS = {
  resting: "#FF2D55",  // Resting heart rate, Rose
  hrAvg: "#0A84FF",    // Average heart rate, Blue
  walking: "#F97316",  // Walking heart rate, Orange
  hrv: "#00A89E",      // HRV, Teal
  sleep: "#5856D6",    // Sleep duration, Indigo
  spo2: "#32ADE6",     // Blood oxygen, Sky blue
  resp: "#00C7BE",     // Respiratory rate, Mint teal
  steps: "#FF9500",    // Steps, Orange-yellow
  exercise: "#34C759", // Exercise time, Green
  vo2: "#8BC34A",      // VO2 max, Yellow-green
  water: "#2196F3",    // Water intake, Blue
  caffeine: "#6F4C5C", // Caffeine, Coffee brown
};
// Colors written inline in the per-item comparison also follow the color table:
// heart rate range #7C3AED, sleep efficiency #BF5AF2, deep sleep #0F4C5C,
// blood pressure #D70015, blood glucose #D97706, Active Energy #FA114F,
// stand time #0EA5C6, walking distance #8D6E63, sleep wrist temperature #FFD60A
```

### Caffeine / Water Conversion

```ts
// Caffeine: the sync field is in grams; the page always displays mg
const caffeineMg = raw.dietary_caffeine_sum == null
  ? null
  : Math.round(raw.dietary_caffeine_sum * 1000);
// Water intake: the sync field is already in mL; null = no data yet, never treat as 0
const waterMl = raw.dietary_water_sum == null
  ? null
  : Math.round(raw.dietary_water_sum);
```

### Manual Update: Poll Until the Update Time Changes

```tsx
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
      setRefreshNote("Updating from Apple Health, usually 1–3 minutes; the latest data will appear automatically when it finishes, no need to reopen the page.");
      setRefreshWatch({ baseline: lastUpdated, deadline: Date.now() + 5 * 60_000 });
    } else {
      setRefreshNote("The update didn't start — please try again later.");
    }
  },
  onError: () => setRefreshNote("The update failed to start — please try again later."),
});

useEffect(() => {
  if (!refreshWatch) return;
  const id = window.setInterval(() => {
    if (Date.now() > refreshWatch.deadline) {
      setRefreshWatch(null);
      setRefreshNote("The update is still running in the background — reopen the page later to see the latest data.");
      return;
    }
    void queryClient.invalidateQueries({ queryKey: ["dashboard"] });
  }, 15000);
  return () => window.clearInterval(id);
}, [refreshWatch, queryClient]);

useEffect(() => {
  if (refreshWatch && lastUpdated && lastUpdated !== refreshWatch.baseline) {
    setRefreshWatch(null);
    setRefreshNote("Update complete — the latest data is below.");
  }
}, [refreshWatch, lastUpdated]);

const refreshBusy = refresh.isPending || refreshWatch !== null;
```

Update button (manual refresh fetches only the last 7 days):

```tsx
<button type="button" aria-label="Refresh data" disabled={refreshBusy}
  onClick={() => refresh.mutate({ wide: false, days: 7 })}>
  {refreshBusy ? "Updating…" : "↻ Update"}
</button>
```

### Auto-Refresh on Open: Trigger Only When Data Is More Than 30 Minutes Old, At Most Once per Open

```tsx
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

```ts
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
    // …the data-fetching instructions for the background task go here;
    // keep the ones your own Space already has…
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

```ts
// Key point (pseudocode): tap anywhere on the page to trigger playback;
// don't use a swipe gesture (it doesn't work in the Muse iOS in-app browser)
let musicDismissed = false; // after manual pause/close, don't auto-resume this open
function tryStartMusic() {
  if (musicDismissed || audio.playing) return;
  audio.play().catch(() => {
    // No interaction yet — wait for the next tap; don't show a prompt bar
  });
}
window.addEventListener("pointerdown", tryStartMusic);
window.addEventListener("click", tryStartMusic);
```

---

## Post-Build Checklist

Check every item after building — if any one is missing, the build isn't done:

- [ ] The Space name and page title are both "Health Report", and the order is summary, comparison analysis, daily comparison charts and trend charts, detailed daily reports and history.
- [ ] All summary cards are present, **each card title bold and in the primary text color**, clearly distinct from the gray subtitles.
- [ ] The Fitness rings target 500 kcal, 30 min, 8 hours; the heart beats to the day's heart rate and states its rhythm.
- [ ] The blood pressure needle sways, the blood glucose droplet floats, the blood oxygen wind lines drift — and all stop when Reduce Motion is on.
- [ ] Sleep efficiency has one decimal place; short nights carry the "how much less than average" note and the "deep sleep is not enough sleep" explanation.
- [ ] Water card: side-by-side layout (text left, cups right), cups in one row, 1 liter per cup, 4 cups by default, auto-add above 4,000 mL, all cups shrink together when there are more; cups with water ripple, empty cups stay still, water is blue `#2196F3`; the bottom note spans the whole card.
- [ ] The comparison analysis starts with an overall conclusion, the per-item list is complete (including water intake and caffeine), and every item has a mini chart (items with too few data points honestly have none).
- [ ] Per-item colors follow the color table: no repeated color values or families — past-date bars at 45% opacity are still distinguishable by eye, especially the four heart rate items.
- [ ] All four daily comparison chart groups are present, with the average dashed line, orange/red thresholds, and gray gaps all correct; the key numbers under the charts are bold and problem areas are colored to match.
- [ ] On days with no blood glucose record, the most recent real record is shown with its date; caffeine with no record shows "No data yet", not 0.
- [ ] Blood lipids are nowhere; sleep apnea is marked Normal (no notification = normal) without "Not synced yet / No data yet" wording; AFib burden follows the user's own situation. No value was invented.
- [ ] Tapping "Update" shows the new numbers within 1–3 minutes without reopening the page, with the "Update complete" note; a manual update still completes on its own while a nightly job is running.
- [ ] Opening during the day (data more than 30 minutes old) auto-refreshes once; reopening right after an update does not refresh again.
- [ ] Music: tapping anywhere on the page starts playback; random first track, can close, can switch tracks; manual pause/close doesn't auto-resume during that open.
- [ ] Light and dark modes have both been checked — no white text on a light background that's hard to read.
- [ ] The nightly 21:30 auto-update is set up, and history reports open by day.

---

## How to Publish to a Repository

1. Create a new empty repository on GitHub (or Gitee), for example named `health-report-space`, set to Public.
2. Put this file in the repository root as `README_EN.md` (and the Chinese version as `README.md`); add a `LICENSE` file using the MIT license template.
3. After committing, anyone opening the repository can see the full instructions and copy the full text to their own Muse to replicate it.
4. For later revisions, update the README files and add a line to "Version Notes" — don't publish a second, contradictory set of instructions.

> This file is itself a distributable finished product: without going through a repository, sending the full text to anyone's Muse is enough to build the same Space or modify an existing one the same way.

## Privacy

- This code package contains only the interface, calculation definitions, and refresh logic. **It contains no one's health data, name, email address, or account.**
- Each person's Space reads their own Apple Health data, and the data stays in their own Space — it never flows back to the original author.
- When sharing screenshots or examples, remember to mask your real values and dates first.

## Version Notes

This final version merges everything below; publish only this one in the repository, and don't publish old versions separately:

- **Original build instructions:** page order, six summary cards, comparison analysis, daily comparison charts, trend charts, daily reports and history, data definitions, missing-data rules, light music, nightly 21:30 auto-update, checklist.
- **2026-12-04 fixes:** manual update switched to polling (every 15 seconds, up to 5 minutes) + separate dedupe keys for manual/nightly + manual fetches only 7 days; per-item colors changed to one color family per metric (including the full color table and the linked deep-sleep color change).
- **2026-12-05 fixes and additions:** auto-refresh on open (triggered when data is more than 2 hours old, at most once per open); water intake and caffeine added (fields, conversions, Watch rules); blood lipids item removed; sleep apnea marked Normal.
- **2026-12-05 evening finalization:** water card changed to dynamic cups (1 liter per cup, 4 cups by default, auto-add above target, all in one row, shrink together when there are more, only filled cups move, blue `#2196F3`, side-by-side layout, bottom note spanning the whole card); summary-card titles bold and darker; music changed to auto-play on page swipe with the prompt bar disappearing once playing; blood glucose droplet gained a floating animation.
- **2026-12-05 night – 2026-12-06 early morning update:** tertiary notes unified at 11px; trailing periods dropped from all notes (only the final one); font weights unified (15px/17px titles bold, 30px large values semibold, 14px small titles bold, 13px pills medium weight); blood glucose comparison chart single-record squashing bug fixed and average dashed line added; coffee card rebuilt (plain-text coffee-type pills, latte sugar selector, intake-time-anchored 6-hour metabolism chart, half-life point labeled with the real clock time, sugar bars varying with sugar amount, medical reference in Simplified Chinese as one paragraph); auto-refresh-on-open threshold changed from 2 hours to 30 minutes; music changed to tap anywhere on the page to start, prompt bar removed entirely (swipe-to-start doesn't work in the Muse iOS in-app browser).

---

*Health Report · Open-Source Code Package · 2026-12-06 Final*
