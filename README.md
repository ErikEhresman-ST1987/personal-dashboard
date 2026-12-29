# Personal Dashboard

A calm, mobile-first personal organizer built with plain HTML, CSS, and JavaScript.

**Live app:** https://erikehresman-st1987.github.io/personal-dashboard/

## Project goals

- Remain fast, understandable, and dependable on iPhone, iPad, Android, and desktop.
- Work offline as an installable Progressive Web App (PWA).
- Save information locally without accounts, subscriptions, or a required backend.
- Preserve existing information when the app changes.
- Add one coherent improvement at a time, then test it through normal use.
- Avoid automatic clearing, moving, hiding, or reinterpretation unless explicitly designed and approved.

## START HERE — Current continuity checkpoint (2026-12-29)

**Current committed baseline: v37.4.** UI-13 compact weekly overview implemented; shared scale, simplified overview colors, today marker, remaining time and compact summaries. Detailed daily timeline and Flexible Focus retained. Ten isolated source/render assertions and app/service-worker syntax passed. Physical acceptance, full migration/restore and independent live deployment verification pending. UI-14 In Progress approved in principle, deferred until UI-13 acceptance.

**Development approach:** This is the operator's most-used personal application, used throughout the day on iPhone. Phone-first acceptance, iPad secondary. Preserve calm visual identity, local-first ownership, existing workflows and data. Read current Module Library authoritative development principles, UI design method and relevant components before planning. Use small meaningful increments, operator approval for consequential changes, implementation and verification, then real-device feedback. Prefer Instant-compatible decomposition. If GitHub execution fails, consult documented Module Library workaround rather than repeatedly retrying blindly.

**Current feature baseline:** Today: ten tasks, five Coming Up entries, grouped overdue/today/one-week/two-week attention with source navigation, daily spiritual and optional meal awareness. Recurring: fifteen weekly/monthly slots, one occurrence advanced per completion. Congregation: fifteen main tasks with three independent subtasks each. Weekly Planner: seven days, 12-hour labels, standing work/lunch and overrides, occupied interval union, available time, live NOW and remaining minutes, date-specific Flexible Focus. Exercise: six quick activity types, optional minutes, multiple entries per day, weekly review/history/backdated entry; no exercise-generated planner/attention entries. Shopping: ten stores, 100 reusable items each, visibility, quantities, purchase and finish-trip workflow; visible stores with outstanding groceries highlighted with remaining counts and total stores to visit; active outline independent. Meals: rolling seven-day dinner/prep, optional Today awareness and shared completion. Spiritual: daily text/reading, study preparation, dated parts/custom activities. Data: collapsed settings, backup/restore, version/check updates, tab visibility/order, reusable lists, ten store editors. Three colors (green/blue/orange) independently combined with light/dark; adaptive alternating row tint. Native expandable entry editors and responsive layout retained.

**Engineering anchors:** index.html contains inline CSS/JS, active-panel rendering and delegated events. normalizedState() migrates defaults; storage key personal-dashboard-v1 and backup format 1 must remain stable. theme and appearance independent; legacy dark migrates to green/dark. exerciseLog supersedes legacy routines retained for compatibility. Shopping expansion preserves existing indices, new stores hidden. outstandingStoreItems(), storesToVisit(), refreshStoreAwareness() derive trip status; no new persisted trip status. Preserve current behavior unless explicitly approved. Version and cache synchronized on releases. Do not uninstall or clear browser data to update. No cloud sync or new dependencies. Actual restore replaces data; use synthetic backups for tests.

**Next session:** Read this checkpoint and live source, confirm v37.4 operator feedback, then plan UI-14 In Progress status with protected scheduling and task persistence. No outstanding modernization roadmap items. Historical release records below remain evidence, not instructions to reimplement features. Module Library case study: ui/CASE-STUDY-PERSONAL-DASHBOARD.md. Live app: https://erikehresman-st1987.github.io/personal-dashboard/

## Historical application overview — v35.8

The following overview is retained for historical context. The START HERE checkpoint above and live source supersede it.

### Today

- Upcoming Attention shows incomplete dated Today, Coming Up, Congregation, Spiritual and Recurring entries overdue or due through today + 14 local calendar days, plus scheduled incomplete Exercise sessions in that forward window. Only visible source tabs are included; blank descriptions and undated entries are excluded. Entries open their source tab.
- Clear Completed controls reset checked Today main tasks and, separately, checked Coming Up entries after confirmation.
- Header displays the full local weekday and date, refreshed on render, minute refresh and foreground return.
- Ten free-text task positions. Existing saved Today task values remain intact when upgrading.
- **Hide completed** is on by default for the main Today list. Completed rows briefly show their checkmark and then close; turning the switch off reveals them in their original slots for review or unchecking.
- Five dated **Coming Up** entries in a collapsible section beneath the main task list.
- The Coming Up heading shows the number of active items and the nearest relevant date while collapsed.
- The Coming Up open or closed state is remembered.
- Coming Up items remain visible with a line through them when completed.

### Congregation

- Fifteen free-text task positions, each with an optional date and three optional collapsible free-text subtasks. Dates apply only to main tasks; no reminders or automatic sorting.
- Clear Completed resets checked main tasks, including their dates and all three subtasks, regardless of subtask checkbox states, after confirmation.
- All completion checkboxes are independent. Hide Completed applies to main tasks only.
- Existing Monthly task values and completion states are retained; no automatic reset.

### Shopping

- Six editable stores with up to 100 reusable items per store. Each store can be shown or hidden through Data; the three new stores are hidden by default. All six store editor sections start collapsed when Data opens.
- **Prepare List** mode selects items for a trip and can optionally assign a trip-specific whole-number quantity from 1–99.
- Quantity stays visually absent when it is not needed; selected items with a quantity show that quantity in **Shop** mode.
- **Shop** mode shows only selected items.
- Items are displayed alphabetically without changing their saved positions.
- Each store’s Data section can permanently alphabetize its filled master-list entries while preserving trip selections, purchases, and quantities.
- Purchased items remain visible with a line through them unless **Hide purchased** is enabled.
- **Finish Trip** clears the current trip selections, purchases, and quantities after confirmation but preserves the reusable master list.

### Meals

- Rolling seven-day view: **Today + the next six days**.
- Each day has an optional Dinner entry and optional Prep entry.
- Dinner and Prep accept free text and offer reusable choices maintained in Data.
- Blank days are valid; Dinner and Prep have independent completion states and confirmed clearing of completed entries. There are no overdue states or long-term meal-history records.
- Past meal days fall away automatically as the rolling window advances.
- No breakfast, lunch, calories, nutrition tracking, recipes, or ingredient system is included.

### Spiritual

- Daily Text checkbox that resets by comparing its saved completion date with the device's local date.
- Daily Bible Reading checkbox with the same automatic daily reset behavior.
- Daily Text and Daily Bible Reading now keep only a rolling 14-day completion record for the Recent Activity view in Data.
- Collapsible Midweek Meeting preparation:
  - Bible Reading
  - Spiritual Gems
  - Living as Christians
  - Congregation Bible Study
- Collapsible Sunday Study with a selectable one-to-five subheadings plus Review Questions.
- Two dated Upcoming Part entries.
- Two dated Custom Activity entries.
- Progress totals appear in each group heading.
- Open and closed group states are remembered.
- Midweek and Sunday have confirmed clear controls.
- Manual sections can clear only completed entries after confirmation.

### Recurring

- Fifteen slots with weekly or monthly recurrence, optional time, duration and category. Completion advances exactly one occurrence, even when overdue; monthly anchors survive short months. Explicit date/repeat edits reset the anchor.
- Completed occurrences are snapshotted in `recurringHistory` before advancing. Older occurrences predating this feature cannot be reconstructed.

### Exercise

- Configurable routines with free-text exercise targets, weekly frequency or selected weekdays, optional time/duration/category, individual checks and session completion. One session per routine per date; completed target snapshots are retained.
- Scheduled sessions feed the planner and incomplete upcoming sessions feed Attention. Flexible unscheduled goals do not reserve time.

### Weekly Planner

- Monday–Sunday, previous/current/next week, selected-day detail, default 6 AM–8 PM with per-weekday configurable planning hours. Derived from source tasks, not duplicate task entry. Source links open corresponding tabs.
- Scheduled blocks use category colors; available personal time teal, work gray, lunch amber. Untimed and outside-window activities are listed separately. Durationless timed markers do not reserve time. Occupied time is the union of clipped intervals; overlaps warn rather than block entry.
- Completed activities retain their scheduled position and occupied time, with muted styling, checkmarks and completion counts. Ordinary tasks disappear when explicitly cleared; operator intends to clear at end of day. Work blocks are not tasks and do not count toward completion.
- Standing work hours repeat per weekday; one shift and optional lunch per day, blank defaults, date-specific overrides including no-work days. Lunch availability is reduced by scheduled activities; work overlaps warn. Normal and override editors save all four time fields together.

### Data

- Header shows the loaded application build via `APP_VERSION` (currently v35.7), not the latest remote release.

- Collapsible Backup & Restore section.
- Collapsible Appearance section with Green, Blue, Orange, and Dark themes.
- Theme changes apply immediately, persist locally, and are included in backup and restore.
- A dated JSON backup contains the complete dashboard state.
- Mobile devices use the share sheet when supported; desktop browsers use a normal download.
- Restore accepts only a recognized backup format and replaces current data after confirmation.
- Legacy Today source list.
- Collapsible **Meals** data with 15 reusable Dinner choices and 15 reusable Prep choices.
- Collapsible **Recent Activity** showing Daily Text and Daily Bible Reading completion for the last 14 local dates; older dates are discarded.
- Collapsible store data with editable store names and reusable shopping items.
- Collapsible Visible Tabs controls for every functional tab.
- Data remains permanently visible so hidden tabs can always be restored.
- Hiding a tab preserves all information saved inside it.

## File structure

| File | Responsibility |
| --- | --- |
| `index.html` | Page structure, styles, state schema, rendering, interaction logic, and service-worker registration. |
| `manifest.webmanifest` | PWA name, display mode, start URL, and colors. |
| `service-worker.js` | Network-first loading, offline app-shell fallback, cache cleanup, and update activation. |
| `README.md` | Current-state handoff, maintenance rules, and test expectations. |

There is no build process, package manager, framework, external runtime dependency, account system, or server-side database.

## Saved-data contract

All user information is stored as JSON in browser `localStorage` under:

```text
personal-dashboard-v1
```

The storage key is the data namespace, not the release number. Do not rename it simply because the app or PWA cache version changes. Renaming it would make existing data appear to disappear.

The saved state currently contains:

- `theme`: the selected Green, Blue, Orange, or Dark appearance palette.
- `tabOrder`: ordered functional tab IDs, normalized to remove duplicates and unknown IDs and append missing IDs.
- `hideCompletedCongregation`: independent main-task visibility preference.
- `hideCompletedToday`: the main Today list's saved Hide completed preference (defaults to on for older saves).
- `choices`: Legacy reusable choices retained for compatibility.
- `tasks`: ten Today tasks and fifteen Congregation tasks (stored under the existing month key), each Congregation task with three subtasks.
- `comingUp`: five dated Today reminders.
- `comingUpOpen`: the remembered open or closed state of the Coming Up section.
- `shopping`: six stores, their visibility, names and master items, trip selections, purchases, optional trip-specific quantities, active store, mode, and hide setting.
- `spiritual`: Daily Text and Daily Bible Reading completion dates, their rolling 14-day activity history, Midweek and Sunday progress, Sunday subheading count, dated manual entries, and collapsible-group state.
- `meals`: reusable Dinner and Prep choices plus dated plans retained only for the active Today + 6-day window.
- `recurring`, `recurringHistory`: standing recurrence entries and completed occurrence snapshots.
- `exercise`: routines and dated session history.
- `plannerHours`: seven weekday planning windows.
- `workSchedule`, `workOverrides`: seven normal work schedules and date-keyed overrides; optional lunch boundaries.
- Schedulable source records support optional `time`, `duration`, `category`; duration choices 15, 30, 45, 60, 90, 120, 180, 240 minutes; categories Exercise, Domestic, Errands, Congregation, Appointment, Personal, Other.
- `visibleTabs`: local visibility choices for every functional navigation tab; Data is excluded and always available.

`normalizedState()` is the migration boundary. Every new saved field must receive a safe default there, and old or malformed state must be normalized before rendering. Existing unrelated fields must remain compatible.

### Backup format and data limitation

Backups use a versioned JSON envelope containing the app identifier, backup-format version, export time, and normalized state. Restore rejects unrelated or unreadable files and limits file size before parsing.

Saved information still belongs to the individual browser installation and does not sync automatically. Use **Save Backup** periodically and keep the JSON file somewhere safe. A backup can also transfer the dashboard to another browser or device.

## Rendering and interaction conventions

- `render()` constructs only the active panel and updates the persistent navigation buttons.
- Event delegation on `main` handles controls added by rendering.
- Text inputs save without a full render to keep mobile typing stable.
- Checkbox rows should update locally when practical so the page does not jump.
- Destructive or broad clearing actions require confirmation.
- Native date inputs are used for lightweight iOS and Android compatibility.
- User-provided text must pass through `escapeHtml()` before entering generated markup.

Active-panel rendering keeps inactive interfaces, especially the large Data interface, out of the document. Switching tabs reconstructs the selected panel from saved in-memory state.

## PWA and release procedure

The service worker uses a network-first strategy. Online responses refresh the cache; cached files provide the offline fallback.

When an app-shell file changes:

1. Make and test the narrow change.
2. Increment `APP_VERSION` in `index.html` and matching `CACHE_NAME` in `service-worker.js`; update current-state documentation and verification record.
3. Confirm every required file remains in `APP_SHELL`.
4. Publish the changed app file first.
5. Publish `service-worker.js` last so the new cache is not activated before its files exist.
6. Re-fetch the published files and verify both the feature markers and cache version.
7. Open the installed PWA online and confirm that it refreshes automatically.
8. Reopen it offline and confirm the app shell and saved state still work.

The current cache is:

```text
personal-dashboard-v35.7
```

A README-only change does not require a cache increment because the README is not part of `APP_SHELL`.

## Required verification for functional changes

- JavaScript syntax checks for the inline app script and `service-worker.js`.
- Whitespace/error check on the proposed diff.
- First-launch defaults.
- Migration from existing saved state.
- Save, close, and reopen persistence.
- Confirmation and cancellation for destructive controls.
- Minimum, maximum, empty, and invalid values where applicable.
- Nearby tabs and data structures remain unchanged.
- Stable text entry without keyboard-driven resizing or unexpected rerendering.
- Comfortable touch targets and scrolling on iPhone-sized screens.
- iPad and desktop layout sanity checks.
- Android-compatible standard controls.
- PWA online update and offline reopening.

Automated tests support these checks, but real use on the installed PWA remains part of verification.

## Current status and possible next steps

### Previously documented as stable (historical test records incomplete)

- Spiritual tab and its reset, progress, date, clearing, and remembered-collapse behavior.
- Shopping trip quantities and their selection, alphabetization, persistence, and Finish Trip behavior.
- Local JSON Backup and Restore in Data.
- Per-store shopping-data alphabetization.

### Implemented; feature-specific verification incomplete

- Rolling seven-day Meals chalkboard with reusable Dinner and Prep choices.
- Fourteen-day Recent Activity for Daily Text and Daily Bible Reading.
- Active-tab-only rendering.
- Per-device Visible Tabs controls with Data permanently available.

### Worth considering after current testing

- Additional organizer tabs only when real use identifies a clear need.

### Structural work to defer until justified

- Split CSS and JavaScript out of `index.html` when another substantial expansion makes the isolated refactor worthwhile.

### Explicitly not implemented

- Accounts or cloud synchronization.
- Automatic weekly clearing.
- Notifications or reminders.
- Automatic deletion of completed or past-due entries.
- A fitness, goals, or habits tracker.

Future ideas are not approved scope merely because they appear here. Continue to use real-world friction to select and approve one isolated update at a time.

### Navigation order

Use Data → Visible Tabs to reorder functional tabs with up/down arrows. Hidden tabs retain their positions; Data stays last. Order is saved locally and included in backups.


## Development record through cache v25

### Purpose and operator workflow

This is a personal organizer, not a general-purpose commercial productivity platform. The operator uses it to organize everyday tasks, shopping, meal preparation, spiritual activities and congregation responsibilities. The design separates operational work from setup: reusable lists and visibility controls belong in Data, while everyday interactions belong in functional tabs. Real use determines whether features earn their place. Preserve local ownership and existing data, prefer small reversible improvements, and avoid extra controls that do not remove an identified friction point.

### Observed development history

The following record is based on the accessible conversation and current repository contents. Earlier release-by-release history, original creation date, and a complete historical test log are unknown. Version numbers below are PWA cache versions, not backup format versions.

| Cache | Change and reason | Technique and evidence |
| --- | --- | --- |
| v18 | Shopping trip-specific quantities; retain reusable item lists. | Optional quantities indexed by master-item position, separate from the master list; user previously reported successful use. Exact earlier implementation history is incomplete. |
| v19 | Replace the dinner/prep chalkboard with a rolling seven-day view; add recent daily spiritual activity. | Local-date keys, reusable choices plus free entry, rolling completion history. Implemented; feature-specific device verification is unknown. |
| v20 | Today dropdowns were not useful because most tasks are unique. | Render all ten slots as text inputs without changing existing task values or checkbox state. User subsequently reported the app was working great; individual regression checks are unknown. |
| v21 | Need three additional stores without cluttering shopping navigation. | Expand normalization defaults to six stores; preserve indices and existing trip data. Per-store visibility defaults to true for the original three, false for the new three. If the active store is hidden, select the first visible store; if none are visible, show instructions. User responded positively; exhaustive visibility/backup tests are unknown. |
| v22 | First store editor opened with 100 entries, forcing unnecessary scrolling. | Remove its conditional open attribute; all six store editors start collapsed. User responded positively. |
| v23 | Monthly tab was unused; replace with Congregation responsibilities. | Retain internal month key and existing task records, expand to fifteen text tasks with three nested optional text subtasks each. Each checkbox is independent. Separate Hide Completed preference; native collapsible subtask sections; remove obsolete Monthly choice editor from Data. User confirmed the feature worked but reported overlapping third subtask. |
| v24 | Third Congregation subtask appeared behind the next main task. | Identified inherited 200px maximum height on shared task cards. Override it only for Congregation; align main checkbox near top so it remains beside main task when expanded. Fix committed; explicit post-fix visual confirmation is unknown. |
| v25 | Operator requested configurable primary navigation order. | Add normalized tabOrder array, move buttons in Data, reorder existing navigation nodes without recreating the panel, preserve hidden tab positions, keep Data last. User explicitly stated testing had not yet occurred. |

### Reusable techniques and lessons

- Prefer stable internal data identifiers over renaming persisted keys when changing visible labels. Congregation reuses the month key to preserve existing records.
- Expand fixed-capacity lists through defaults and normalization, not by clearing existing arrays. Nested subtasks are normalized individually and missing entries receive blank defaults.
- Keep visibility separate from stored content. Hiding a store or tab does not delete its data. Preserve hidden tab positions when reordering.
- Distinguish independent completion controls from parent-child automation. The operator explicitly chose independent main and subtask checkboxes.
- Use native details/summary elements for optional content and large setup lists. Collapse by default where scanning is more important than immediate access to all fields.
- When extending a shared UI pattern, inspect inherited constraints. The Congregation overlap was caused by the Today card maximum height; the targeted override avoids changing Today behavior.
- Use tap-friendly arrows instead of drag-and-drop for a short navigation list. The choice of arrows and keeping Data last were assistant design decisions accepted in the conversation, not original explicit requirements.
- Persist text while typing without reconstructing the active panel. Reconstruct only when needed, and update navigation or configuration fragments independently where practical.
- Separate cache version, storage namespace, and backup format. Publish the cache change last, and never rename the storage namespace for a UI release.

### Verification boundaries and known limitations

Current source and service-worker cache v25 were inspected for this documentation. Repository writes are not proof of GitHub Pages deployment, browser execution, successful migration on a real installation, or offline operation. The accessible record does not establish a completed automated syntax or regression suite for these releases; an earlier syntax-check attempt could not be completed. Do not label these tests as passed without new evidence.

Recent Activity records completion dates, not a historical observation of every missed day. Dates before the feature started cannot be reconstructed from older saves; an empty completion indicator is not proof of a missed activity. The native Meals datalist interface may vary by browser; consistent iOS selection behavior has not been established in the accessible record. The rolling Meals window currently discards plans outside the active date range; behavior after device-clock changes or restoring a differently dated backup has not been verified.

The original three stores, Monthly migration, independent subtask states, hidden tab/store data preservation, v24 layout fix, v25 tab ordering, backup round trips and offline reopening should be included in future regression checks. The next meaningful verification is normal use of v25 on the installed PWA, especially reorder/hide/reveal, reopening, and backup/restore. No new application behavior is authorized by this documentation.

### v26 — Congregation dates

Added a native optional date input below each main task description. Dates are stored on the existing month task records, normalized to blank for older saves, and included in JSON backups. Subtasks and checkbox behavior are unchanged. The operator explicitly excluded reminders. Device verification pending.


### v27 — Upcoming Attention and completed-entry clearing

Operator confirmed v26 date fields worked well. Instead of background alerts, the approved design is an offline Today overview of incomplete dated Congregation main tasks and Spiritual Upcoming Parts and Custom Activities. No notifications, server, calendar integration or additional persisted fields are needed. The overview derives from existing state, sorts by date (oldest first), labels overdue and today entries, and disappears when empty. It refreshes on rendering Today and returning to the visible app. The assistant chose to exclude hidden source tabs so every displayed entry has a usable navigation destination; hiding a tab does not delete its data. Spiritual links also expand the relevant group. The overview does not include Today Coming Up itself or Meals.

Clear Completed is available separately for Today main tasks, Coming Up, and Congregation. Count checked records, confirm destructive action, replace only checked records with deep clones of their original blank defaults, save and render. Congregation main checkbox alone determines eligibility, as explicitly approved: clearing removes description, date, all three subtasks and their checkbox states even if a subtask remains unchecked. Unchecked main records and their subtasks remain untouched. Fixed slot counts and positions are preserved. Existing Spiritual clearing controls are unchanged.

Current handoff: cache v27; storage namespace personal-dashboard-v1 and backup format unchanged. No schema migration required for v27. Previous v26 dates are user-confirmed working; v27 source implementation is committed but device and regression verification remain pending. Test overdue, today, +7 days, +8 days, undated, completed, blank and hidden-source entries; source navigation and Spiritual group expansion; empty overview; cancellation and confirmed clearing in each of the three sections; checked parent with unchecked subtasks; preservation of incomplete entries and fixed positions; save/reopen, backup/restore, offline operation and theme readability. No background notification behavior is promised. Earlier history and verification gaps remain recorded above.

### v28 — Main task schedules and meal completion

Operator approved optional native date and time fields on all ten Today and fifteen Congregation main tasks; subtasks remain unchanged. Existing dates are preserved and missing schedule fields normalize to empty strings. Today attention now also collects Today main tasks and Coming Up, retaining Congregation and Spiritual sources, hidden-tab exclusion and the inclusive seven-calendar-day window. A date is required for attention; time alone is stored but does not trigger attention. Sort by date then time (untimed first); timed entries become overdue after their local scheduled time, untimed entries after their date. Refresh on Today edits, rendering, foreground return and once per minute while visible. Today links scroll to the relevant task or expand Coming Up. No system notifications.

Meals now stores independent dinnerDone/prepDone booleans on each dated plan. Older plans default to unchecked. Checking requires a nonempty entry; editing resets its completion. Clear Completed confirms and clears only checked Dinner/Prep fields, preserving unchecked fields and reusable choices. The seven-day rolling window remains unchanged. Main task clearing also clears new schedule fields through existing blank defaults.

Handoff: cache v28, storage key and backup format unchanged. v27 received positive operator feedback, but individual checklist results were not supplied. v28 device verification pending: date/time editing and clearing, attention updates on Today without tab switching, overdue time boundary, date-only entries, navigation, independent meal checks, clearing/cancellation, older backup compatibility, save/reopen, mobile layout and offline operation. No automated browser test performed.

### v29 — Two-week attention window

Operator requested a 14-day lookahead instead of seven days. Upcoming Attention now includes incomplete qualifying entries through local today + 14 calendar days inclusive, plus overdue entries. This supersedes the seven-day attention window described in earlier history; the Meals rolling window remains seven days. No other behavior or data schema changes. Cache v29; device verification pending (day +14 included, day +15 excluded, overdue retained). Operator reported the v28 refinements were helpful; individual verification results were not supplied.

### v30 — Recurring tab (approved design; implementation pending)

Operator approved a new Recurring tab with 15 reusable task positions, task description, next due date, optional local time, and weekly or monthly recurrence. Weekly repeats on the same weekday; monthly repeats on the originally selected calendar day, clamped to the last day in shorter months without losing the original day anchor. Completing an occurrence advances its due date to the next scheduled occurrence and resets its checkbox rather than deleting the task. Overdue occurrences remain visible until completed. Tasks can be edited or deleted. Include recurring entries in Today's existing 14-day Upcoming Attention overview with date/time ordering and source navigation. Integrate tab visibility and ordering, local persistence, JSON backup/restore, and offline operation. Preserve existing data and storage namespace. No background notifications or external services.

Status: v29 remains the implemented baseline; operator responded positively to the two-week window. v30 design approved, not yet coded or verified. Before implementation, define handling of multiple missed occurrences and explicit date edits to the monthly anchor; test weekly rollover, short months and leap years, completion, editing/deletion, attention inclusion, tab settings, older backups and offline persistence. Update cache version only when implementation is committed.

### v29.1 — Attention weekday indicators

Added bold local weekday abbreviations M, T, W, TH, F, SA, SU before attention dates. All currently implemented sources use the shared renderer. No schema or scheduling changes. Cache v29.1; device verification pending. Recurring v30 remains design-only in this repository as of this change. Afternoon Planner is a brainstorming proposal, not approved or implemented.

### Approved development roadmap — scheduling, exercise and afternoon planning

Operator approved the following direction, subject to refinement through real use. v29.1 weekday indicators are committed; device verification remains pending. v30 Recurring remains implementation pending.

- v30: implement previously approved Recurring tab.
- v31: add optional estimated duration and category to schedulable activities; preserve existing data. Categories: Exercise, Domestic, Errands, Congregation, Appointment, Personal, Other. Untimed activities do not occupy timeline blocks; timed activities without duration appear as markers and do not claim available time.
- v32: Exercise tab with weekly progress overview, configurable routines, daily/weekly/multiple-times-weekly frequency, selected weekdays or flexible weekly targets, optional scheduled time and estimated duration, individual exercises and targets (sets/reps/distance/duration), exercise/session completion and history. Scheduled sessions feed Upcoming Attention and Afternoon Planner; flexible unscheduled goals remain in Exercise. Preserve history when routine targets change.
- v33: Afternoon Planner is a derived view, not a separate task-entry system. Tuesday and Thursday 12:30–4:30 PM local time, eight hours total weekly. Collect scheduled activities from Today, Coming Up, Congregation, Spiritual, Recurring and Exercise. Color-coded categories, available time, conflict detection, source navigation, previous/current/next week, side-by-side on larger screens and day selector on small screens. No duplicate task entry. Recurrence projections and completed-session handling require explicit verification. Calculate occupied time from union of clipped time intervals, not sum of overlapping blocks.

All increments retain offline/local ownership, existing backup compatibility, configurable tab visibility/order, and mobile-first design. Verify each increment independently before proceeding. This is an approved direction, not a claim of implementation; no app code or cache changes in this documentation update.

### v30 — Recurring implementation

Implemented 15 recurring slots, optional time, weekly/monthly repeat, confirmed completion advancing one interval (including overdue occurrences), confirmed clear, monthly day anchor retained through short months; explicit date or repeat edits reset anchor. Integrated next outstanding occurrence into 14-day attention with source navigation, existing tab settings and normalized local/backup state. Storage key and backup format unchanged. Both inline scripts parsed and eight date checks passed (weekly/year rollover, short months, anchor restoration, leap year and invalid date). Browser/device, backup restore and offline verification pending. Supersedes earlier v30 pending status. Next increment after acceptance: v31 scheduling durations and categories.

### v31–v33 combined update

v30 accepted. v31 optional time/duration/category fields; v32 exercise routines, weekday or flexible weekly targets, daily completion and historical target snapshots; v33 derived Tuesday/Thursday afternoon planner, recurrence projection, clipped union of occupied intervals and overlap warning, week navigation and source links. Exercise targets are free text; one session per routine per date. Mobile layout stacks both days. Existing storage key and backup version retained. Syntax, five interval cases and migration/roundtrip checks passed; device, offline and restore tests pending.

### v33.1 — Afternoon Planner readability and available time

User confirmed v33 loaded successfully, existing data was preserved, and initial functionality worked. During real-use testing, the user requested 12-hour time and visually distinct unscheduled periods. v33.1 implements explicit AM/PM start/end labels and chronological available-time rows with teal shading and dashed borders, also represented in the timeline. Available periods are derived from the complement of the union of duration-bearing activities clipped to 12:30–4:30 PM. Overlapping activities do not double-count occupied time; activities without duration remain markers and do not consume available minutes. No storage schema, backup format, or schedule data changes. Cache advanced to `personal-dashboard-v33.1`.

Verification: both scripts passed syntax validation; five gap cases (empty, interior booking, clipped overlap, fully booked, durationless marker) and three time-format cases passed. User responded positively to v33.1. Detailed device testing, offline reopening and actual backup restoration have not been explicitly confirmed. Retain v30 backup until verification is complete.

### v34–v34.2 — Weekly Planner and release visibility

v34 expands the planner to Monday–Sunday, default 6 AM–8 PM, configurable per weekday, selectable weekly overview and daily details. Untimed and outside-window activities remain visible separately. Six interval tests and syntax checks passed; user reported updates working well during ongoing testing.

v34.1 retains completed activities in the planner, with muted styling, checkmarks, daily counts and distinct overview bars. Completed time remains occupied. Recurring completion snapshots persist when dates advance; completed exercise sessions remain visible. Ordinary tasks disappear when explicitly cleared from source tabs; user approved this end-of-day workflow. Earlier recurring history cannot be reconstructed. Syntax checks passed; detailed device verification remains ongoing.

v34.2 displays `APP_VERSION` in the Data tab header, identifying the loaded HTML build rather than the latest remote release. Release procedure: update `APP_VERSION` in index.html, document changes and verification limits in README, advance matching `CACHE_NAME` in service-worker.js, verify both version strings and syntax, then confirm displayed version on device after online refresh. Current version: v34.2. Storage key and backup format unchanged. Offline and actual restore verification remain pending.

### v35 — Standing Work Schedule

Weekly Planner supports per-weekday work hours and optional lunch, configured on selected day under Work schedule. Date-specific overrides and no-work days supported. Work blocks occupy time without counting as tasks; lunch gaps and personal gaps calculated separately, scheduled activities consume either and work overlaps warn. Defaults blank; local storage and backup format retained with optional normalized fields. Syntax and five work schedule checks passed; device, offline and restore verification pending. Version and cache v35.

### v35.1 — Today date header

Today header replaces static item count with full local weekday, month, day and year. Refreshes on render, existing minute attention refresh and return to foreground. Syntax and fixed-date formatting checks passed; device verification pending. Version and cache v35.1; no data or backup changes.

## Continuity checkpoint — 2026-12-10

**Committed baseline:** v35.1. Source and cache version strings re-fetched and matched. No application changes in this checkpoint. Operator reported v34 updates working well during real use and approved the completed-item retention workflow. v35/v35.1 automated checks are recorded above; full device, offline and actual backup restoration verification remain unconfirmed. Do not represent these as passed.

**Pending proposal — Daily Meal Awareness (candidate v35.2):** Operator wants today's meal prep visible without a scheduled time, particularly Tuesday, Thursday and weekends; crockpot timing is managed by the operator. Proposed dedicated amber Today's Meals section on Today, derived from existing `mealPlanFor(localDateKey())` and its `prep`, `dinner`, `prepDone`, `dinnerDone` fields. Include only populated entries; hide empty section; synchronize completion with Meals, retain completed reminders visibly until cleared; no timeline occupancy, overdue warnings, duplicate records or additional configuration. Dinner inclusion and direct completion are proposed design choices, not yet explicitly approved. Respect local-date rollover and existing meal retention. No implementation yet. Await operator approval or revised direction before changing code.

**Engineering handoff:** `index.html` contains state, rendering and delegated events; `normalizedState()` is migration boundary; `scheduledItems(date)` derives activities, `plannerIntervals()` calculates clipped occupancy, `workParts()` and `splitWorkGaps()` handle work/lunch, `plannerMarkup()` renders weekly/day views, `attentionMarkup()` and `refreshAttention()` handle outstanding reminders and date refresh, `mealPlanFor()` provides existing dated meal state. Preserve `personal-dashboard-v1` storage key and backup format 1. Keep app version, cache and README synchronized on functional releases. Documentation-only edits do not bump app version.

### v35.2–v35.3 — implemented together

Operator approved per-date meal awareness default unchecked. Meals checkbox stores awareness on dated plan; Today shows populated prep/dinner only when enabled, with shared completion, no schedule occupancy. Existing rolling retention applies. Planner today-only red NOW marker, elapsed shading, past incomplete labels, remaining minutes in current available block and weekly bar marker. Minute and foreground refresh update clock DOM without rerendering work editors. Daily marker is placed below current block or between blocks, not proportionally within a card. Syntax passed; device, persistence, rollover, offline and restore verification pending. Supersedes pending proposal. Current baseline v35.3; storage key and backup format unchanged.

### v35.4 — Dynamic Available Time

Operator confirmed v35.3 loaded, awareness defaults unchecked, enabled meals appear, completion synchronizes and current-time line displays. Requested improvement: long free blocks obscure the current position. Approved v35.4 splits the current free or lunch interval visually at NOW, mutes elapsed portion, preserves future category styling, and shows remaining personal/lunch minutes separately from full-day totals. Updates on existing minute/foreground clock refresh; no stored schedule changes. Scheduled activity cards remain intact. Syntax and five remaining-time boundary tests passed; device visual behavior, live refresh, offline and actual restore remain unconfirmed. Current baseline v35.4.

### v35.5 — Flexible Focus

Operator accepted v35.4 after successful real use. Approved one optional date-specific focus objective in selected-day Weekly Planner, entire planning day or custom window, optional lunch inclusion, no minimum gap, purple derived focus opportunities, potential/remaining minutes and opportunity count, Finish Focus releases all intervals. Save focus applies editor changes; unchecked by default. `flexibleFocus` date-keyed optional normalized state; `focusGaps` intersects existing free gaps with focus window without creating tasks or changing occupancy; clock refresh preserves split and elapsed presentation. Availability totals include focus as otherwise free time, not additional occupied time. No actual-work tracking. Syntax and four focus checks passed (window clipping, lunch inclusion, disabled, whole day). Device, persistence, offline and actual restore pending. Storage key and backup format unchanged. Current baseline v35.5.

### v35.6 — Daily Spiritual Awareness

Operator accepted v35.5 in real use. Approved daily text and daily Bible reading on Today when incomplete, independent persistent preferences in Spiritual > Today Awareness, both default enabled including older backups. Uses existing spiritual-daily handler and date/history fields; completed rows disappear immediately and section disappears when empty. Next local date restores enabled rows; hidden Spiritual tab suppresses awareness consistent with existing attention behavior. No meeting prep duplication or planner scheduling. Existing storage key and backup format retained. Syntax and six awareness scenarios passed (initial, one complete, both complete, next day, disabled preference, hidden tab); device synchronization, persistence, deployment and offline verification pending. Current baseline v35.6.

### v35.7 — App icon

Approved citrus-orange compass. 192px two-color PNG derived from approved artwork for Apple touch icon and manifest; scalable SVG interpretation for browser favicon and manifest. Both cached offline. No task or storage changes. Device install and deployment verification pending. Back up data before any reinstall; existing home-screen icons may retain cached artwork.

### v35.8 — Upcoming Attention refinement

Approved rolling urgency labels: Overdue (including past same-day time), Today, Within 1 week (days 1–7), Within 2 weeks (days 8–14). Existing inclusive 14-day horizon, overdue retention, sorting and source links unchanged. Status above date/time, red urgent, amber soon, normal later, muted date, dark-mode colors. No storage changes. Eight date boundary checks and script syntax passed; device and deployment verification pending. Exercise redesign deferred; icon reinstall pending operator backup.

### v35.9 — Simple Exercise Log

Operator accepted v35.8 in real use. Exercise redesigned as six quick activity tiles, optional duration (reset after recording), multiple daily entries, Monday–Sunday totals and activity markers, week navigation, expandable history, deletion and backdated entry. No exercise-generated planner blocks or attention reminders. Today otherwise unchanged. New exerciseLog array in existing backup format; completed legacy sessions migrate once with original routine name and unspecified actual duration, original routines retained in stored data but not exposed. Empty new log takes precedence to avoid resurrecting deleted records. Correct entries by deleting and re-recording. Syntax, migration, aggregation and JSON roundtrip checks passed; device and deployment verification pending.

### v35.9.1 — Exercise visibility and manual updates

Operator reported blank Exercise tab. Root cause: new section used panel without active, hidden by existing CSS. Corrected active class. Restored manual Check for Updates near top of Data, directly below version and helper, with status and online check/reload. Syntax and source checks passed; device and live deployment pending. No data changes.

### v36.0 — UI-01 Today modernization

Approved roadmap UI-01 Today, UI-02 shared Today/Recurring/Congregation entries, UI-03 shell, UI-04 planner, UI-05 exercise, UI-06 shopping/meals, UI-07 spiritual/organizational, UI-08 Data, UI-09 integration. Module Library UI Design Method v1.0 and E06 operator-preferred B inform calm personal command environment. Today groups immediate and future attention, preserves source links and 14-day horizon, uses wider layout at 850 CSS px with awareness beside attention and two-column task list; narrow single column. Existing editors unchanged pending UI-02. Storage and backup unchanged. Syntax and synthetic grouping boundary test passed; actual deployment, responsive and device regression pending.

### v36.1 — UI-02 task entries

Operator tested v36.0 and reported improvement. Today, Recurring and Congregation main entries now use readable wrapping summaries and native expandable editors with live summary updates. Existing slots, completion, recurrence, scheduling, persistence and backup schema unchanged. Congregation populated subtasks initially expanded with counts; recurring completion remains visible. Attention source links open contextual editor. Coming Up unchanged. Syntax and three summary checks passed; deployment and real-device regression pending.

### v36.2 — UI-03 shell and navigation

Operator praised UI-02 as a huge upgrade. Compact compass header, scrollable ordered tabs and section chooser honoring visibility/order, compact section headings, 850px general tablet shell and retained 1100px Today. No state/schema changes. Syntax and source wiring checks passed; browser, deployment and physical device verification pending.

### v36.3 — UI-04 Weekly Planner

Operator accepted UI-03 and clarified everyday all-day iPhone usage: phone-first acceptance, tablet enhancements secondary. Compact week rows, selected-day totals and remaining/focus summaries before contextual settings, readable event hierarchy, collapsible color key, tablet side-by-side at 850 CSS px. Existing scheduling and clock functions unchanged. Syntax and five function preservation checks passed. Deployment, browser and device testing pending.

### v36.4 — UI-05 exercise journal

Operator praised UI-04. Primary acceptance is everyday iPhone use. Exercise uses six distinct inline SVG activity icons, larger capture controls, readable weekly totals and day markers, contextual history and manual entry, and a two-column layout at 850 CSS pixels. Capture remains first on phones. Exercise recording, deletion, history, normalization and aggregation unchanged. Syntax, six icon outputs and three function preservation checks passed. Deployment and physical device testing pending.

### v36.5 — UI-06 shopping and meals

Operator accepted UI-05 as quick, easy and intuitive. Shopping gains larger controls, store heading and live purchase progress. Meals gains contextual dinner/prep editors with live summaries, current-day emphasis and wider tablet layout. Existing state and completion handlers retained; awareness control remains visible. Syntax and seven control wiring checks passed; live deployment and device regression pending.

### v36.6 — UI-07 Spiritual

Operator accepted UI-06, especially store visibility. Larger daily and study controls, live meeting preparation progress, read-first upcoming/custom entries with contextual editors and attention navigation, two-column groups on wider tablets. No storage changes. Syntax and eight control wiring checks passed. Deployment and physical regression pending.

### v36.7 — UI-08 Data & Settings

Operator tested and accepted UI-07. Update center, data protection, personalization, reusable lists and reference headings; larger controls and prominent backup group. Data navigation label retained, all existing settings action bindings preserved, no storage or backup changes. Syntax and exact action inventory comparison passed. Deployment and physical regression pending.

### v37.0 — UI-09 integration

UI-08 accepted by operator. Shared focus, input sizing, narrow header, reduced motion and save failure feedback; cache cleanup scoped to dashboard prefix. Storage key and backup format unchanged. 19 synthetic regression assertions passed (normalization, backup validation, scheduling, focus, recurrence, exercise, themes). No physical Safari, live offline or performance measurements in this increment. Final operator acceptance complete: all seven v37.0 checks passed (version, navigation, Today/Planner, persistence, themes, airplane-mode reopening, JSON backup export). Module Library case study: ui/CASE-STUDY-PERSONAL-DASHBOARD.md.

### v37.1 — UI-10 Adaptive Row Shading

Approved post-modernization visual refinement. CSS-only theme tint, filtered sibling parity for visible rows, excluding removing rows and non-entry siblings. Applies to attention groups, task lists, Coming Up, shopping, spiritual rows, meal awareness and day cards, exercise history, reusable choices and scheduled planner activities. Planner free/work/lunch/focus blocks retain semantic colors. Completed rows retained by existing settings remain in parity and keep existing completion styling. No data, event or backup changes; JavaScript syntax and exact script comparison except version passed. Requires modern Safari filtered nth-child and has support. Physical visual and deployment verification pending.

### v37.2 — UI-11 Independent Color and Appearance

UI-10 operator accepted. Independent color and light/dark mode, six combinations, coordinated row tint. Legacy dark migrates to green/dark; legacy colors default light. Storage key and backup envelope unchanged. Eleven isolated preference normalization/roundtrip checks and syntax passed; full state regression harness did not run (missing exercise helper). Physical rendering, actual restore and deployment pending.

### v37.3 — UI-12 Expanded Shopping & Store Awareness

UI-11 operator accepted. Ten stores, four new hidden slots; existing normalization preserves original slots and backup envelope. Visible stores with selected unpurchased items receive theme-aware highlight, remaining count and independent active outline. Store count excludes hidden stores. Purchase/unpurchase updates immediately; selection and finish use existing render. Eight synthetic awareness assertions and script syntax passed. Full backup migration, live deployment and physical Safari acceptance pending.


### v37.4 — UI-13 Compact Weekly Overview

Shared week scale across planning windows; compact rows, separate actual-today label and selected outline, live remaining personal/lunch time, elapsed shading, simplified overview colors including Flexible Focus, durationless activity markers and conditional overlap warning. Daily timeline, scheduling engine, focus editor, storage key and backup format unchanged. Ten isolated assertions and syntax checks passed. Full migration/restore, physical layout, offline and independent live deployment checks pending. UI-14 deferred until operator evaluation.
