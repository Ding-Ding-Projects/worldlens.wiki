# GitHub Pages feature parity

The documentation website is a user-facing application. Desktop and mobile views therefore share
the same navigation, localization, appearance, search, notification, accessibility, export, and
safety contracts wherever a static browser origin can provide them truthfully.

## Responsive side navigation

- A first visit at 720 CSS pixels or narrower starts with left/right navigation collapsed.
- The brand and a minimum-size expand button always remain reachable.
- Collapse and expand retain keyboard focus and expose synchronized `aria-controls`,
  `aria-expanded`, and localized labels.
- A deliberate visitor choice persists across reloads and viewport changes; reset returns to the
  responsive default.
- Top and bottom placements remain complete horizontal strips.

香港粵語：窄畫面側欄唔再霸住半版，收埋之後仍然有清楚、夠大、鍵盤撳得到嘅展開掣。
用戶揀過嘅狀態會記住；reset 先會返去跟畫面闊度決定。

## Shared-feature inventory

The committed `PAGES_FEATURE_COVERAGE` list contains 41 explicit categories. Each applicable item
names its implementation and verification files. Features that cannot honestly run in a static
browser—such as hidden local Git repositories, native editor discovery, repository publishing,
native filesystem paths, archive packaging, an application HTTP API, and installed-binary
updates—stay visible with a concrete reason. The optional spoken narrator is recorded as optional
and not enabled rather than quietly treated as mandatory or already shipped.

The two newest guarded categories are not paper entries:

- **Scheduled settings and external sources** provides versioned, bounded language/appearance
  rules across date, time, weekday, timezone, cross-midnight and equal-endpoint windows. A rule can
  use local state, a bounded HTTPS/loopback JSON API, or a Home Assistant `input_boolean` or
  `binary_sensor`. Credentials remain vault references; validation, timeouts, response bounds,
  precedence, history and base-value recovery are explicit.
- **Resizable and draggable panel geometry** covers settings panels, tab panels, anchored panels
  and interactive overlays. All resize, clamp to the viewport, persist per surface, reset and have
  keyboard controls; the two floating classes also drag.

The detailed canonical article is
[`docs/pages-feature-parity.md`](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/docs/pages-feature-parity.md).

## Compact proof

Branch commit
[`5a6dd201e4aa1ba5eb41a044017c39c79ff36a31`](https://github.com/Ding-Ding-Projects/material-bluemap/commit/5a6dd201e4aa1ba5eb41a044017c39c79ff36a31)
contains eighteen machine-readable production-site records and fourteen genuine headless captures.
The proof drives ten routes rather than only Home:

| Surface | Viewport | Scale | Result |
|---|---:|---:|---|
| Home navigation | 360×640, 390×844, 414×896 | 100% | Collapsed/expanded state, toggle, ARIA and focus exact |
| Home navigation, bilingual | 390×844 | 200% | Longest labels fit in collapsed and expanded states |
| Settings and Schedules | 390×844, 1024×768 | 100% | Guided editor and provenance surface fit |
| Search/regex and command teleport | 360×640, 390×844 | 100% and 200% | Anchored builder/palette remain bounded |
| Appearance and changelog/date | 414×844, 414×896 | 100% | Intended inner scrollers classified; no accidental clip |
| Notifications, tab/group menus, exports/bulk | 390×844, 414×896 | 100% | Exact interactive routes complete |

The driver records the complete overflow candidate list instead of truncating it at forty. Every
candidate is classified as accidental clipping or a deliberate bounded internal scroller; accidental
clipping, an undersized target, missing toggle, broken `aria-controls`, hidden-navigation mismatch,
or incorrect final state fails the run.

![Guided scheduled-settings editor in compact bilingual mode](https://raw.githubusercontent.com/Ding-Ding-Projects/material-bluemap/5a6dd201e4aa1ba5eb41a044017c39c79ff36a31/docs/screenshots/pages-parity-schedule-390x844-bilingual.png)

![Command palette and teleport results at compact 200% scale](https://raw.githubusercontent.com/Ding-Ding-Projects/material-bluemap/5a6dd201e4aa1ba5eb41a044017c39c79ff36a31/docs/screenshots/pages-parity-command-390x844-bilingual-2x.png)

## Hosted branch proof

Run
[`31167316215`](https://github.com/Ding-Ding-Projects/material-bluemap/actions/runs/31167316215)
is terminal green at exact commit `5a6dd201e4aa1ba5eb41a044017c39c79ff36a31`:

- lint, all 13 workspace builds and all 13 typechecks passed;
- 648 test files and 9,539 tests passed; five files and 18 opt-in tests skipped;
- workflow lint, seven BlueMap implementation builds and the real Java CLI round trip passed;
- Windows Squirrel installer, generated-world render and the 15m49s screenshot capture passed; and
- release publication was correctly skipped on this phase branch.

## Verification boundary

The screenshots, metrics and hosted run prove the source branch and its built artifacts. They do
not prove the live Pages origin has updated. Live deployment remains tracked in issue
[#92](https://github.com/Ding-Ding-Projects/material-bluemap/issues/92) until default-branch ancestry,
terminal CI, the Pages workflow, and the published URL are all read back.

## Suggested pages

- [Home](Home)
- [Live documentation site](https://ding-ding-projects.github.io/material-bluemap/)
- [Issue #92](https://github.com/Ding-Ding-Projects/material-bluemap/issues/92)
