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
use local date/time/weekday windows, a bounded JSON API, or a Home Assistant boolean entity. The
Home Assistant token lives only in page-session memory; `off` falls through to the next matching
rule. Every docked panel and transient popover/menu shares persisted, viewport-bounded resize
controls; transient surfaces drag and all have keyboard and reset paths.

The source-level verification boundary is documented in the repository's
[design/HANDOFF.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/HANDOFF.md)
and [design/ROADMAP.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/ROADMAP.md).

## Verification boundary

The rejected-proof repair is on branch commits
[`82139b484903d81997e11306292983dbd55a608f`](https://github.com/Ding-Ding-Projects/material-bluemap/commit/82139b484903d81997e11306292983dbd55a608f)
and [`28902b48ed3c8aa3a7314c6aff791952908c97e7`](https://github.com/Ding-Ding-Projects/material-bluemap/commit/28902b48ed3c8aa3a7314c6aff791952908c97e7).
Eighteen machine-readable production-build records and fourteen genuine headless captures cover ten
routes at compact 360, 390 and 414 CSS-pixel viewports, bilingual 390 CSS pixels at 200%, and a
1024 CSS-pixel desktop. All 18 records use schema version 2. The driver records every overflow
candidate, classifies intended internal scrollers, and reports zero accidental clipping or
undersized targets. It also checks both toggle inversions and localized label changes, the exact
final collapse state, toggle visibility, hidden navigation, `aria-controls`, focus retention,
scenario identity, and complete classification.

Hosted run
[`31173078455`](https://github.com/Ding-Ding-Projects/material-bluemap/actions/runs/31173078455)
is the exact run for the current branch tip. It is **running**; no terminal hosted conclusion is
claimed yet. Local lint, all 13 package typechecks, the workspace build, and full `pnpm test:ci` are
terminal green.

That branch proof is not the live website. Issue
[#92](https://github.com/Ding-Ding-Projects/material-bluemap/issues/92) remains open until the
change reaches the default branch, the Pages workflow completes, and the published URL is read
back. The green phase-branch CI proves the source and build, not the live website.
