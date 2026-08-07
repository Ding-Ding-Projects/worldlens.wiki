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

The committed `PAGES_FEATURE_COVERAGE` list contains 39 explicit categories. Each applicable item
names its implementation and verification files. Features that cannot honestly run in a static
browser—such as hidden local Git repositories, native editor discovery, repository publishing,
native filesystem paths, archive packaging, an application HTTP API, and installed-binary
updates—stay visible with a concrete reason. The optional spoken narrator is recorded as optional
and not enabled rather than quietly treated as mandatory or already shipped.

The detailed canonical article is
[`docs/pages-feature-parity.md`](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/docs/pages-feature-parity.md).

## Compact proof

Branch commit
[`11a5c2131099eefa1773e153c4c0be974d23a33a`](https://github.com/Ding-Ding-Projects/material-bluemap/commit/11a5c2131099eefa1773e153c4c0be974d23a33a)
contains six genuine production-site captures and their machine-readable metrics:

| State | Viewport | Scale | Result |
|---|---:|---:|---|
| Compact collapsed | 360×640 | 100% | No horizontal overflow, clipping, or undersized controls |
| Compact collapsed | 390×844 | 100% | No horizontal overflow, clipping, or undersized controls |
| Compact collapsed | 414×896 | 100% | No horizontal overflow, clipping, or undersized controls |
| Bilingual compact collapsed | 390×844 | 200% | English and Cantonese visible; no measured defects |
| Bilingual compact expanded | 390×844 | 200% | Expanded rail fits; no measured defects |
| Desktop expanded | 1024×768 | 100% | Full navigation visible; no measured defects |

![Bilingual compact site with expanded side navigation](https://raw.githubusercontent.com/Ding-Ding-Projects/material-bluemap/11a5c2131099eefa1773e153c4c0be974d23a33a/docs/screenshots/pages-parity-390x844-bilingual-2x-expanded.png)

## Verification boundary

The screenshot and metrics prove the local production build at the branch commit. They do not
prove the live Pages origin has updated. Live deployment remains tracked in issue
[#92](https://github.com/Ding-Ding-Projects/material-bluemap/issues/92) until default-branch ancestry,
terminal CI, the Pages workflow, and the published URL are all read back.

## Suggested pages

- [Home](Home)
- [Live documentation site](https://ding-ding-projects.github.io/material-bluemap/)
- [Issue #92](https://github.com/Ding-Ding-Projects/material-bluemap/issues/92)
