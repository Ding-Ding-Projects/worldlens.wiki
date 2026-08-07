# Material BlueMap

The project documentation is published at the [Material 3 site](https://ding-ding-projects.github.io/material-bluemap/).

## Pages surface

The site uses a browser-style tab shell with repository-backed changelog entries, command
palette navigation, responsive documentation, per-element appearance editing, dynamic tab-group
discovery searches, searchable tab, group, overflow, and page-action menus, and a render-console
article reachable from the landing page. Every search field keeps plain text as the default and
exposes its own anchored regex builder. Clearing notification history, closing pages, removing a
group, and both bulk-close directions use the site's two-key super-confirmation gate.

Left and right navigation now have an accessible collapse control. A compact first visit starts
collapsed without hiding the expand target, an explicit visitor choice persists, and switching to
top or bottom keeps the complete horizontal strip. The tested hand-written inventory covers 41
shared user-facing requirements and records explicit browser-only boundaries instead of silently
dropping them. See [GitHub Pages feature parity](GitHub-Pages-feature-parity).

香港粵語：手機窄畫面個側欄而家真係識收埋，又會留返個夠大嘅展開掣；用戶自己揀過嘅
狀態會記住。41 項功能清單逐項有 source 同 test 證據，唔會用「網站細細地」做走數通行證。

Settings also has a guided **Schedules** tab for versioned language and appearance rules. Rules can
use local date/time/weekday windows, a bounded JSON API, or a Home Assistant boolean entity. Every
settings panel, tab panel, anchored panel and interactive overlay shares persisted,
viewport-bounded resize controls; floating panels also drag and all four classes have keyboard and
reset paths.

The source-level verification boundary is documented in the repository's
[design/HANDOFF.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/HANDOFF.md)
and [design/ROADMAP.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/ROADMAP.md).

## Verification boundary

The responsive-navigation source is on branch commit
[`5a6dd201e4aa1ba5eb41a044017c39c79ff36a31`](https://github.com/Ding-Ding-Projects/material-bluemap/commit/5a6dd201e4aa1ba5eb41a044017c39c79ff36a31).
Eighteen machine-readable production-build records and fourteen genuine headless captures cover ten
routes at compact 360, 390 and 414 CSS-pixel viewports, bilingual 390 CSS pixels at 200%, and a
1024 CSS-pixel desktop. The driver records every overflow candidate, classifies intended internal
scrollers, and reports zero accidental clipping or undersized targets. It also checks the exact
final collapse state, toggle visibility, hidden navigation, `aria-controls`, and focus retention.

Hosted run
[`31167316215`](https://github.com/Ding-Ding-Projects/material-bluemap/actions/runs/31167316215)
is terminal green at that exact commit: 648 test files and 9,539 tests passed, with five files and
18 opt-in tests skipped. Workflow lint, all seven Java builds, the real Java CLI round trip,
Windows Squirrel installer, generated-world render, and screenshot capture passed. Release
publication was correctly skipped because this is a phase branch.

That branch proof is not the live website. Issue
[#92](https://github.com/Ding-Ding-Projects/material-bluemap/issues/92) remains open until the
change reaches the default branch, the Pages workflow completes, and the published URL is read
back. The green phase-branch CI proves the source and build, not the live website.
