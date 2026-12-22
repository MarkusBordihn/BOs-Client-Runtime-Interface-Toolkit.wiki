# Configuration

This page lists the settings of the client, the commands that need the server and the request
limits. You need it when the defaults do not fit your setup, for example a read-only observer, a
recording or a tool that sends many requests.

Every toolkit file lives in `config/client_runtime_interface_toolkit/`; the client settings are in
`toolkit.properties`. The client reads the file once while it starts, so restart the client after
an edit. It writes the file back with a comment for every key, adds missing keys with their
defaults and keeps keys it does not know. A malformed or out of range value is logged and replaced
with the default.

## Runtime profile

`runtime_profile` decides how far the toolkit reaches into input, focus and presentation. Pick the
profile that matches who is in front of the client:

| Profile               | Meant for                                                                  |
|-----------------------|----------------------------------------------------------------------------|
| `attended` (default)  | Someone sits in front of the client; a click into the window takes the mouse back. |
| `test`                | Unattended test runs: low volume, no music, fast graphics, 30 frames per second, a render distance of at most 4, and on Windows the window moves to another virtual desktop. |
| `benchmark`           | Like `test`, but keeps the player's graphics and frame rate and sets a render distance of 12. |
| `movie`               | Watching or recording: full volume without music, a visible pointer and gliding cursor moves. |
| `observer`            | The player keeps mouse, focus and pause, and no overlay is drawn. This does not make the client read only; `control_access=none` does. |
| `custom`              | Setting every key in the file yourself.                                    |

Every profile except `custom` pins the keys below and writes its values back into the file. An
edit to a pinned key is replaced on the next start and logged.

| Key                                  | attended | test     | benchmark | movie    | observer  |
|--------------------------------------|----------|----------|-----------|----------|-----------|
| `mouse_grab_policy`                  | attended | never    | never     | never    | vanilla   |
| `disable_pause_on_lost_focus`        | true     | true     | true      | true     | false     |
| `control_overlay`                    | hint     | intro    | intro     | intro    | off       |
| `master_volume_limit_percent`        | 100      | 10       | 10        | 100      | 100       |
| `mute_music`                         | false    | true     | true      | true     | false     |
| `skip_first_launch_hints`            | false    | true     | true      | false    | false     |
| `confirm_experimental_world_warning` | false    | true     | true      | false    | false     |
| `frame_rate_limit`                   | 0        | 30       | 0         | 0        | 0         |
| `render_distance_limit`              | 0        | 4        | 0         | 0        | 0         |
| `render_distance`                    | 0        | 0        | 12        | 0        | 0         |
| `reduced_graphics`                   | false    | true     | false     | false    | false     |
| `move_window_to_other_desktop`       | false    | true     | false     | false    | false     |
| `show_pointer`                       | false    | false    | false     | true     | false     |
| `show_autosave_indicator`            | true     | false    | true      | false    | true      |
| `cursor_glide_ticks`                 | 0        | 0        | 0         | 8        | 0         |
| `cursor_path`                        | straight | straight | straight  | natural  | straight  |
| `recording_preset`                   | 1080p    | test     | test      | 1080p    | unchanged |

No profile changes a transport, security or rate limit key, `control_access`,
`allow_multiplayer_control`, `server_cooperation`, the window size, `gui_scale` or
`recording_display_mode`. What `GameClient.launch()` sets is listed under
[Request limits](#request-limits).

## All keys

"While attached" means while a session is attached or a client test runs. The player's own value
returns when the session ends. A limit of `0` leaves the player's value alone.

### Transport and security

| Key                                | Default     | Meaning                                                         |
|------------------------------------|-------------|-----------------------------------------------------------------|
| `enabled`                          | `true`      | Starts the runtime interface when the client starts.            |
| `bind_address`                     | `127.0.0.1` | Loopback addresses only; any other value falls back to `127.0.0.1`. |
| `port`                             | `25599`     | Port of the WebSocket and the HTTP endpoints. `0` takes a free port and writes it to `session.json`, so several clients can run side by side. |
| `remote_connections`               | `false`     | Reserved; `true` is refused and logged.                         |
| `authentication`                   | `true`      | Reserved; `false` is refused and logged.                        |
| `rate_limit_per_second`            | `20`        | Requests per second of an authenticated session, see [Request limits](#request-limits). |
| `rate_limit_burst`                 | `40`        | Burst size of that budget.                                      |
| `allowed_origins`                  | empty       | Comma separated browser origins that may use the secret.        |
| `screenshot_rate_limit_per_second` | `2`         | Screenshots per second for the whole client, 1 to 10.           |
| `screenshot_max_window_pixels`     | `8294400`   | Refuses `space=window` captures above this many pixels.         |
| `max_binary_frame_bytes`           | `8388608`   | Largest encoded image or evidence file, 1 MiB to 32 MiB.        |
| `control_access`                   | `full`      | `full` reads and drives the client, `none` only reads.          |
| `allow_multiplayer_control`        | `true`      | `false` also refuses control on an offline-mode server on this machine, see [Multiplayer](Multiplayer). |
| `server_cooperation`               | `accept`    | `reject` refuses every server grant and sends no hello to any server, see [Commands that run on the server](#commands-that-run-on-the-server). |

A request whose `Origin` header is not in `allowed_origins` is refused, except a pairing through
`browser.pair`, see [Authenticating](WebSocket-API#authenticating). A native tool sends no `Origin`
and is not affected.

With `control_access=none` no input, camera or control command exists, the mouse is left alone and
no overlay is drawn, whatever the profile says. It also leaves out every command and capability of
add-ons and other extensions, because they may drive the client.

### Input, presentation and performance

| Key                                  | Default    | Meaning                                                       |
|--------------------------------------|------------|---------------------------------------------------------------|
| `disable_pause_on_lost_focus`        | `true`     | Keeps the game running while attached, so an unfocused window still renders. |
| `mouse_grab_policy`                  | `attended` | `attended` grabs the mouse again when somebody clicks into the focused window, `never` keeps the desktop cursor free, `vanilla` turns the protection off. |
| `control_overlay`                    | `hint`     | On-screen notice that the toolkit drives the client.          |
| `master_volume_limit_percent`        | `100`      | Volume ceiling while attached, 0 to 100.                      |
| `mute_music`                         | `false`    | Silences the music while attached.                            |
| `skip_first_launch_hints`            | `false`    | Turns the first launch hints off once at start.               |
| `confirm_experimental_world_warning` | `false`    | Answers the experimental settings warning of a modded world with "Proceed" while attached. No backup is made. |
| `frame_rate_limit`                   | `0`        | Frame rate ceiling while attached, 10 to 260.                 |
| `render_distance_limit`              | `0`        | Render distance ceiling in chunks while attached, 2 to 32. The simulation distance follows, at least 5. |
| `render_distance`                    | `0`        | Render distance set once when a session attaches, 2 to 32. Wins over `render_distance_limit`. |
| `reduced_graphics`                   | `false`    | Fast graphics without clouds and entity shadows while attached. |
| `move_window_to_other_desktop`       | `false`    | On Windows, moves the game window to another existing virtual desktop at start and gives the focus back. No desktop is created. |
| `show_pointer`                       | `false`    | Draws a pointer where the toolkit moved the cursor and a ring where it clicked. |
| `show_autosave_indicator`            | `true`     | `false` hides the "Saving world" indicator while attached.    |
| `cursor_glide_ticks`                 | `0`        | Ticks a cursor move on a screen glides when the caller gives no duration, 0 to 200. `0` jumps. |
| `cursor_path`                        | `straight` | `natural` bends a gliding cursor slightly and eases in and out, the same way on every take. |
| `window_width`, `window_height`      | `0`        | Resize the window at start, up to 16384. Set both or neither; `0` leaves the window as it opened. |
| `gui_scale`                          | `-1`       | GUI scale at start. `-1` keeps the player's scale, `0` is automatic, 1 to 8 pins the factor. |
| `reset_profile_on_start`             | `false`    | Writes `gui_scale` and the focus behavior of the profile into `options.txt` at start. `false` changes only the live window. |

`control_overlay=hint` shows an introduction and asks for a click while the mouse is kept free,
`intro` only shows the introduction and `off` draws nothing. The overlay never appears in a
screenshot. `render.settings` can override `show_pointer` and `show_autosave_indicator` per
session.

`skip_first_launch_hints` closes the accessibility onboarding, ends the tutorial and turns off the
first join, multiplayer, bundle and Realms hints once the client finished loading its resources.
The change is saved into the client's options.

### Queues and limits

| Key                                  | Default | Meaning                                                          |
|--------------------------------------|---------|------------------------------------------------------------------|
| `action_queue_capacity`              | `32`    | Pending input actions across all sessions, 1 to 256.             |
| `action_deadline_millis`             | `2000`  | Drops a queued action that did not run in time, 50 to 10000.     |
| `gui_max_widgets`                    | `500`   | Widgets reported per screen inspection, 16 to 4096. A larger screen is cut off and marked as truncated. |
| `gui_max_depth`                      | `12`    | Nesting levels a screen inspection walks, 1 to 32.               |
| `event_queue_capacity`               | `256`   | Events buffered per session, 16 to 4096. A session that stops reading loses the oldest events and gets `events.dropped`. |
| `wait_max_timeout_millis`            | `60000` | Longest timeout a `wait.until` may ask for, 100 to 600000.       |
| `companion_feed_max_rate_per_second` | `5`     | Highest frame rate a companion feed may ask for, 1 to 20.        |

### Game commands

A command runs only when a mod released it to the toolkit or `command_allowlist` names it, and
`command_blocklist` does not name it. `command.run` and `control.command.run` follow the same rule.
On a multiplayer server the server has to consent as well, see [Multiplayer](Multiplayer).

| Key                   | Default   | Meaning                                                                |
|-----------------------|-----------|------------------------------------------------------------------------|
| `command_run_enabled` | `true`    | `false` refuses every game command.                                    |
| `command_allowlist`   | empty     | Comma separated command names that a session may run although no mod released them. Every entry is logged at start. |
| `command_blocklist`   | see below | Commands the toolkit never runs, even when a mod or the allowlist releases them. A removed default entry is logged at start. |

Both lists take names without slash or arguments; an entry with arguments is ignored and logged.
The default blocklist is `ban`, `ban-ip`, `banlist`, `datapack`, `deop`, `execute`, `function`,
`kick`, `op`, `pardon`, `pardon-ip`, `restart`, `schedule`, `setidletimeout`, `stop` and
`whitelist`. `execute`, `function`, `schedule` and `datapack` are on it because each of them runs
other commands.

### Evidence and recording

| Key                           | Default      | Meaning                                                     |
|-------------------------------|--------------|-------------------------------------------------------------|
| `diagnostics_enabled`         | `true`       | Offers `diagnostics.get` with uptime, queue depths, latencies and drop counters. It reports no addresses, player names or file paths. |
| `evidence_enabled`            | `true`       | Writes run bundles to `evidence/`. `false` also turns off the run and recording commands and the evidence endpoint. |
| `evidence_keep_runs`          | `20`         | Run bundles kept on disk, 1 to 500.                         |
| `evidence_snapshot_ring_size` | `200`        | Snapshots buffered per run, 10 to 5000.                     |
| `recording_preset`            | `1080p`      | Window size and frame rate for a provider that records the window, such as OBS. |
| `recording_display_mode`      | `borderless` | How a preset as large as the monitor is shown. `fullscreen` uses exclusive fullscreen, `windowed` refuses such a preset. |

The preset `test` records 1280x720 at 30 frames per second, `1080p`, `1440p` and `2160p` record at
60, and `unchanged` leaves the window alone. While a recording runs, the game frame rate is capped
at 120, or 30 for `test`. Recording itself is described in [Addon-Recording](Addon-Recording).

## Commands that run on the server

Some commands change or read the world through the server instead of the client, so they work only
where the server takes part. `contract.get` marks them with `availability` `singleplayer` and
`server-granted`.

Most of them belong to the capability `world.setup`, which prepares a test scene:

| Area       | Commands                                                                              |
|------------|---------------------------------------------------------------------------------------|
| Player     | `control.player.teleport`, `control.player.gameMode`                                  |
| Inventory  | `control.inventory.give`, `control.inventory.clear`                                   |
| World      | `control.world.time`, `control.world.gameRules`, `control.world.difficulty`, `control.world.weather`, `control.world.data`, `control.world.fill`, `control.world.reset`, `control.world.structure.place` |
| Entities   | `control.entity.spawn`, `control.entity.remove`, `control.entity.clear`               |
| Scoreboard | `control.scoreboard.objective`, `control.scoreboard.display`, `control.scoreboard.score`, `control.scoreboard.team` |
| Commands   | `control.command.run`                                                                 |

`control.world.structure.save` works only for the host of a singleplayer or opened world.
`state.server.player.get` reads the server's view of the own player. `state.block.get` and
`state.entities.get` read the client's world, but on a multiplayer server they need the server's
consent.

The host of a singleplayer or opened world may use all of them. On a multiplayer server, world
setup needs a Fabric, Forge or NeoForge server with the toolkit mod that lists the player and sets
`cooperation_world_setup=true`. The Paper plugin never grants world setup. See
[Multiplayer](Multiplayer) for every way a server consents.

Operator rights or the singleplayer host are needed for `control.world.data`,
`control.world.reset` and `control.entity.clear`, and for operator content in the other commands:
blocks that cannot be broken (such as command blocks and barriers), the debug stick, item or
entity NBT, entity types reserved for operators, and structures holding such blocks.
`control.world.data` runs `/data` with operator rights and without the chat length limit.
`control.command.run` runs a command with the player's own rights and without chat feedback.

With `server_cooperation=reject` the client offers none of them, not even in singleplayer: the
`control.*` commands and `state.server.player.get` do not exist, and `state.block.get` and
`state.entities.get` answer `CAPABILITY_UNAVAILABLE`.

## Request limits

A request over budget is answered with `RATE_LIMITED`. Send it again after `retryAfterMillis` from
the error data.

| Budget for                                | Size                                                        |
|-------------------------------------------|-------------------------------------------------------------|
| An authenticated session                  | `rate_limit_per_second` requests per second with bursts of up to `rate_limit_burst` (default 20 and 40). |
| A session that has not authenticated yet  | 5 requests per second.                                      |
| All HTTP endpoints together               | One budget of the same size as a session's.                 |
| Screenshots of all sessions together      | `screenshot_rate_limit_per_second` (default 2, at most 10). A request waits up to one second for its turn before it is refused. |
| One player on a server                    | 10 cooperation requests per second, whatever the client allows. The server-side commands above count against it, and this refusal carries no `retryAfterMillis`. |

Commands a session runs indirectly, such as the entries of an add-on timeline, count against the
budget of that session.

A client started by `GameClient.launch()` gets `runtime_profile=test`, `port=0`,
`rate_limit_per_second=100`, `rate_limit_burst=200` and `screenshot_rate_limit_per_second=10`. An
attached client keeps its own file.
