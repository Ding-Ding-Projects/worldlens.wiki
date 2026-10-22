# Rendering controls and server startup

## Change speed without restarting a render

Open the active render panel and choose a speed. Local rendering applies operating-system process priority immediately; local container rendering changes its CPU quota. Worker count and Java thread priority remain launch-time settings. The result states what changed now and what requires a new render.

Dynamic mode is an optional per-render control. It samples CPU deltas, available memory, responsiveness and idle duration, with hysteresis and a cooldown. Measured pressure reduces scheduling; idle headroom restores normal scheduling. A manual choice disables dynamic mode. Completion and cancellation remove its timer. SSH and WSL live adjustment remain unavailable rather than pretending to adjust the launcher.

## Watch the map while rendering

View live progress becomes available once map metadata and textures exist. It opens saved terrain without stopping the render. Visible tiles are refreshed while rendering, including previously missing tiles, without moving the camera. A newly opened panel retrieves the current preview state. Output verification still runs at completion.

## Close the window safely

Normal close keeps active rendering in the background. Reopen Worldlens through its tray icon or normal shortcut. If the tray cannot be created, the application minimizes instead. Stop explicitly before quitting early. Force termination, host shutdown and power interruption require the existing interrupted-render recovery; they do not promise uninterrupted work.

## Use an installed WSL distribution

Select WSL and an installed user distribution. Internal Docker distributions are excluded. Paths are translated through that distribution. If suitable Java is absent, verified Temurin is installed in the application's user-scoped Linux directory. The selected distribution remains attached to resume metadata. Cancellation checks the owned Linux process identity and waits for its actual exit; it never terminates the distribution. An unconfirmed stop retains the running state and permits retry.

## Find configuration controls

The configuration header identifies the real folder or unsaved defaults. Save-disabled explanations stay visible, and guidance follows the active tab. All eight tabs, advanced fields, search builders, serialization and raw-file recovery remain. Expand and collapse controls change group navigation without removing fields.

## Diagnose a local server that does not start

Start retains the local process across later Status, Console and Stop requests. Launch errors and early exits expose bounded diagnostics. Running-state refresh observes later exits; a successful process launch is distinct from a ready Minecraft server.

A missing Java executable inside a retired versioned Worldlens installation can be rediscovered from verified current bundled or provisioned Java. Custom Java paths retain their explicit selection. A missing server JAR requires a valid installed server file. An occupied port must be resolved by the owner; Worldlens does not silently select another port or stop another service. Existing EULA choices are preserved.

## Verified scope

At main ae1df096, integrated WSL checks passed 80 cases, adaptive checks passed 64, and server lifecycle checks passed 80. The exact Windows root build passed. A real Ubuntu render completed and promoted its map; a separate cancellation saved output and removed its owned Linux process. A real isolated Paper 26.3 fixture reached readiness, returned protocol 777 status and stopped with exit code 0. Actual dynamic idle/pressure decisions and manual override were observed. Normal close and reopen retained the same rendering process.

Configuration presentation matrix, a follow-up management-panel status correction, final packaged delivery and installed-update verification were still pending at this documentation checkpoint. This page does not claim those checks passed.
