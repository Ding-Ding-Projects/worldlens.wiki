# Material BlueMap

The project documentation is published at the [Material 3 site](https://ding-ding-projects.github.io/material-bluemap/).

## Pages surface

The site uses a browser-style tab shell with repository-backed changelog entries, command
palette navigation, responsive documentation, per-element appearance editing, dynamic tab-group
discovery searches, and searchable tab, group, overflow, and page-action menus. Every search
field keeps plain text as the default and exposes its own anchored regex builder.

The source-level verification boundary is documented in the repository's
[design/HANDOFF.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/HANDOFF.md)
and [design/ROADMAP.md](https://github.com/Ding-Ding-Projects/material-bluemap/blob/main/design/ROADMAP.md).

## Verification

The latest local workspace gate covers 323 test files, 5,108 passing tests, and 23 skipped
tests, with typecheck, lint, production build, and generated-changelog checks recorded in the
handoff. Hosted CI and Pages deployment status are linked from the project Discussion while
they run; a pending workflow is not described as a successful deployment.
