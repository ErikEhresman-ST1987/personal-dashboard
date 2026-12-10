# Personal Dashboard — Personality Themes & Engagement
Version 1.0 | 2026-12-10
Status: SHELVED — concept reference only; not approved for implementation.
Baseline: v35.5, Flexible Focus accepted by operator in real use.

## Purpose
Make daily use more enjoyable through optional visual personality and meaningful feedback, without compromising the plain dashboard's speed, clarity, reliability or operator control. Engagement means voluntary return because the tool is useful and pleasant, not maximizing screen time.

## Candidate themes
| Theme | Visual language | Example copy |
|---|---|---|
| Classic | Existing plain interface; no extra graphics | Existing labels |
| The Collective | Green circuitry, geometric cube, restrained sci-fi instrumentation | Chaos is futile. You will become organized. |
| The Homestead | Small barn, fields, crops, warm landscape | Cultivate your day. Good things grow with care. |
| Mission Control | Starfield, planet silhouettes, spacecraft instrumentation | Make every orbit count. Systems online. |

Names, slogans and artwork are concepts, not final decisions. Other themes may be considered later. Classic should remain default and instantly selectable. Personality selection should be independent of existing green/blue/orange colors and dark mode.

## Engagement ideas, in suggested priority order
1. Optional compact header banner: identity and a short theme-specific phrase, with no extra interaction.
2. Meaningful accomplishment feedback derived from existing task completion: circuitry segments, growing plants, or mission indicators. Count only actual populated tasks; do not imply all daily obligations are captured. No new completion requirements.
3. Small themed emblems for Flexible Focus or the planner, without replacing functional labels or semantic colors.
4. Occasional restrained encouragement on genuine completion; avoid repetitive messages, popups or forced interaction.
5. Optional time-of-day lighting on a static landscape or space banner, updated on existing refresh events rather than continuous animation.

These are hypotheses for future evaluation, not researched engagement claims. Do not introduce points, currencies, streak penalties, artificial rewards, leaderboards, notifications or engagement tracking. Do not imply that elapsed focus time was actually worked. Preserve the distinction between free time, focus opportunities, work, lunch, overdue tasks and NOW.

## Technical guardrails
- Operator-first: reliability, ease, speed, clarity, then appearance.
- CSS and deterministic lightweight SVG preferred; target under 50 KB incremental assets per theme (proposed budget, not measured).
- No external libraries, remote asset requests or continuous animation; offline compatible.
- Preserve navigation, input controls, task behavior, planner calculations, accessibility, contrast and touch targets.
- Avoid meaningful loss of screen space, especially on iPhone; support iPad and desktop.
- No change to existing local storage key or backup format; if eventually implemented, normalize optional theme preference and default older backups to Classic.
- Review current Module Library graphics guidance before prototyping; it has not been inspected for this concept note. Reuse proven techniques where applicable, not assumed capabilities.

## Deferred development path
When explicitly reactivated:
1. Review Module Library and current production baseline; agree on smallest meaningful scope.
2. Create isolated visual test page with Classic and three candidate themes, using representative mock data. Do not change production dashboard.
3. Compare on iPhone/iPad, light/dark and existing colors; measure asset sizes and check readability, layout, accessibility and responsiveness.
4. Operator selects preferred designs and placement; reject anything that adds friction.
5. Only after explicit approval integrate incrementally; verify existing data, planner, Flexible Focus, meal awareness, theme switching, offline, backup/restore and version/cache consistency.
6. Evaluate in real daily use: does it make the dashboard more pleasant without adding time or distraction? Remove elements that fail.

## Hold condition
No implementation, production changes, version increment or reorganization authorized by this note. Keep v35.5 functionality stable. Broader application consolidation is a separate future discussion. Resume only at operator request.
