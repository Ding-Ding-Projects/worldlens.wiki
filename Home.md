# Material BlueMap

The project documentation is published at the [Material 3 site](https://ding-ding-projects.github.io/material-bluemap/).

## Pages surface

The site uses a browser-style tab shell with repository-backed changelog entries, command
palette navigation, responsive documentation, per-element appearance editing, dynamic tab-group
discovery searches, searchable tab, group, overflow, and page-action menus, and a render-console
article reachable from the landing page. Every search field keeps plain text as the default and
exposes its own anchored regex builder.

The source-level verification boundary is documented in the repository's
[design/HANDOFF.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/HANDOFF.md)
and [design/ROADMAP.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/ROADMAP.md).

## Verification

The current default-branch local workspace gate at `2887d71dcd2593b723b73529603656a448bc3b32`
covers 349 test files, 5,602 passing tests, and 3 skipped tests, with all 13 package typechecks,
lint, production build, and generated-changelog checks passing. The Pages workflow for this SHA
is [run 30947383413](https://github.com/Ding-Ding-Projects/material-bluemap/actions/runs/30947383413)
and the CI workflow is [run 30947383497](https://github.com/Ding-Ding-Projects/material-bluemap/actions/runs/30947383497);
both are pending at the time of this edit. A pending workflow is not described as a successful
deployment.
