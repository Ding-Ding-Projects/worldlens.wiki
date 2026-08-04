# Material BlueMap

The project documentation is published at the [Material 3 site](https://ding-ding-projects.github.io/material-bluemap/).

## Pages surface

The site uses a browser-style tab shell with repository-backed changelog entries, command
palette navigation, responsive documentation, per-element appearance editing, dynamic tab-group
discovery searches, searchable tab, group, overflow, and page-action menus, and a render-console
article reachable from the landing page. Every search field keeps plain text as the default and
exposes its own anchored regex builder. Clearing notification history, closing pages, removing a
group, and both bulk-close directions use the site's two-key super-confirmation gate.

The source-level verification boundary is documented in the repository's
[design/HANDOFF.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/HANDOFF.md)
and [design/ROADMAP.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/ROADMAP.md).

## Verification

The current default-branch local workspace gate at `ecc5168e94234f87ebdcd595a1655dfebfa723b6`
covers 349 test files, 5,602 passing tests, and 3 skipped tests, with all 13 package typechecks,
lint, production build, and generated-changelog checks passing. The Pages workflow for this SHA
is [run 30949965713](https://github.com/Ding-Ding-Projects/material-bluemap/actions/runs/30949965713)
and the CI workflow is [run 30949965048](https://github.com/Ding-Ding-Projects/material-bluemap/actions/runs/30949965048).
The Pages build job has passed and Deploy to Pages is queued; CI has a green jar job while its
remaining checks are queued. A pending workflow is not described as a successful deployment.
