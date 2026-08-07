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
top or bottom keeps the complete horizontal strip. The tested hand-written inventory covers 39
shared user-facing requirements and records explicit browser-only boundaries instead of silently
dropping them. See [GitHub Pages feature parity](GitHub-Pages-feature-parity).

香港粵語：手機窄畫面個側欄而家真係識收埋，又會留返個夠大嘅展開掣；用戶自己揀過嘅
狀態會記住。39 項功能清單逐項有 source 同 test 證據，唔會用「網站細細地」做走數通行證。

The source-level verification boundary is documented in the repository's
[design/HANDOFF.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/HANDOFF.md)
and [design/ROADMAP.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/ROADMAP.md).

## Verification boundary

The responsive-navigation source is on branch commit
[`11a5c2131099eefa1773e153c4c0be974d23a33a`](https://github.com/Ding-Ding-Projects/material-bluemap/commit/11a5c2131099eefa1773e153c4c0be974d23a33a).
Six real local production-build captures and matching JSON records cover compact 360, 390, and
414 CSS-pixel viewports, bilingual 390 CSS pixels at 200% in both collapsed and expanded states,
and a 1024 CSS-pixel desktop. Each reports zero document/body horizontal overflow, zero clipped
controls, zero undersized targets, and focus retained through both toggle actions.

That branch proof is not the live website. Issue
[#92](https://github.com/Ding-Ding-Projects/material-bluemap/issues/92) remains open until the
change reaches the default branch, CI is terminal green, the Pages workflow completes, and the
published URL is read back. The earlier failed CI run and its exact two-test correction are recorded
on the issue rather than rewritten into a pretend success.
