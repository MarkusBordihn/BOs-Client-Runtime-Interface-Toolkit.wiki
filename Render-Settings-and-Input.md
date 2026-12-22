# Render Settings and Input

Render settings decide what the client draws, so a screenshot or a recording shows only what it
should. The input commands drive keys, mouse, camera and screens. Both are commands of the
WebSocket API; from a test you mostly reach them through [Helpers and Waits](Helpers-and-Waits)
and the calls shown under [From a test](#from-a-test).

## Render settings

`render.settings.set` changes only the settings it names and keeps every other one.
`render.settings.get` lists what the toolkit currently holds. `render.settings.reset` puts back the
named `keys`, or all of them without `keys`. The end of the session that changed a setting puts it
back as well. The answer of `set` lists the settings it could not apply under `unsupported`.

### GUI and HUD

| Setting             | Values  | Effect                                                         |
|---------------------|---------|----------------------------------------------------------------|
| `gui`               | boolean | `false` hides the whole GUI as F1 does, also behind a screen   |
| `hud`               | boolean | `false` hides hotbar, bars, item name and effects              |
| `crosshair`         | boolean | `false` hides the crosshair                                    |
| `hand`              | boolean | `false` hides the hand                                         |
| `chat`              | boolean | `false` hides the chat on screen; messages still arrive        |
| `actionBar`         | boolean | `false` hides the message above the hotbar; titles stay        |
| `scoreboard`        | boolean | `false` hides the sidebar on this client only                  |
| `nameTags`          | boolean | `false` hides names above players, named mobs and armor stands |
| `toasts`            | boolean | `false` hides toasts                                           |
| `autosaveIndicator` | boolean | `false` hides the "Saving world" indicator, `true` shows it    |
| `guiScale`          | 0 to 8  | GUI scale, 0 is automatic; never saved to `options.txt`        |
| `recipeViewer`      | boolean | `false` hides the item list of EMI, JEI and REI on screens     |

`hud: false` keeps the crosshair, the action bar, the scoreboard and overlays added by other mods.
The game shows at most the largest `guiScale` the window fits. Forge 1.20.1 never draws the
autosave indicator, so `autosaveIndicator` has no effect there; the screen shown while leaving a
world stays in any case.

`recipeViewer` sets EMI, JEI and REI alike, whichever are loaded, and puts each back to its own
state with the reset. EMI's config and recipe tree buttons hide with the item list, even when its
config shows them always. Without any of them `set` reports it as unsupported. Every render settings
answer lists the loaded viewers under `recipeViewers`, each with `viewer` and `visible`, so a scene
can check what the player would see. Client test sessions hide the item list by default; set
`recipeViewer: true` in `withRenderSettings` to keep it.

### World look

| Setting         | Values                        | Effect                           |
|-----------------|-------------------------------|----------------------------------|
| `dayTime`       | 0 to 23999                    | day time in ticks                |
| `daylightCycle` | boolean                       | `false` stops the time           |
| `weather`       | `clear`, `rain`, `thunder`    | weather                          |
| `weatherCycle`  | boolean                       | `false` stops the weather        |
| `particles`     | `all`, `decreased`, `minimal` | particle level                   |
| `clouds`        | `off`, `fast`, `fancy`        | cloud mode                       |
| `fog`           | boolean                       | `false` hides fog                |
| `perspective`   | `first`, `back`, `front`      | camera perspective               |

The four time and weather settings change the single player world and are put back with the
reset. On a server `set` reports them as unsupported. Without `daylightCycle: false` the time moves
on from `dayTime`. `back` and `front` are the third person views of the perspective key.

### Client options

| Setting              | Values   | Effect                                              |
|----------------------|----------|-----------------------------------------------------|
| `brightness`         | 0 to 100 | brightness slider from Moody to Bright, in percent  |
| `renderDistance`     | 2 to 32  | chunks; a server caps it to its own view distance   |
| `simulationDistance` | 5 to 32  | chunks; only a single player world follows it       |
| `soundVolume`        | 0 to 100 | master volume in percent, 0 mutes the client        |

`soundVolume` replaces `master_volume_limit_percent` of the runtime profile until the reset. The
light level of the world stays as it is with any `brightness`.

### Pointer and cursor

| Setting        | Values  | Effect                                                         |
|----------------|---------|----------------------------------------------------------------|
| `pointer`      | boolean | `true` draws a pointer and a click ring on screens             |
| `systemCursor` | boolean | `false` hides the operating system cursor over the game window |

The pointer shows where the toolkit moved the cursor on an open screen, and a fading ring shows
where it clicked. Screenshots never contain the system cursor; `systemCursor: false` is for screen
recordings.

Without `pointer` and `autosaveIndicator`, `show_pointer` and `show_autosave_indicator` of the
[runtime profile](Configuration#runtime-profile) decide: only `movie` shows the pointer, `test` and
`movie` hide the autosave indicator.

### Render profile

`render.profile` pins what lets two screenshots of the same scene differ.

| Parameter     | Values                      | What it does                                         |
|---------------|-----------------------------|------------------------------------------------------|
| `preset`      | `deterministic`, `vanilla`  | `deterministic` (default) pins the scene, see below. |
| `dayTime`     | ticks                       | The frozen time; without it the time freezes as is.  |
| `weather`     | `clear`, `rain`, `thunder`  | The pinned weather, default `clear`.                 |
| `hud`         | `shown`, `hidden`           | Pinned only when named.                              |
| `perspective` | `first`, `back`, `front`    | Pinned only when named.                              |

`deterministic` pins particles, clouds, day time and weather, and stops the daylight and weather
cycle. `hud: "hidden"` hides the whole GUI as F1 does, chat included, also behind an open screen.
This equals `gui: false` of `render.settings`, not `hud: false`.

`preset: "vanilla"` takes no other parameter and puts back every setting except `guiScale` and
`recipeViewer`. The end
of the session that asked for the profile does the same.

### From a test

`CLIENT.renderSettings(Parameters)` sends `render.settings.set`. After the test the runner resets
the named keys and applies the session settings again.

```java
CLIENT.renderSettings(Parameters.of().with("hud", false).with("actionBar", false));
```

A client test session starts with `chat`, `toasts` and `recipeViewer` off and a clear noon, see
[Test Runner](Test-Runner#around-every-test). `withRenderSettings` on the builder changes these
defaults for the whole session, for example to show the chat again:

```java
@RegisterExtension
static final GameClientExtension CLIENT =
    GameClientExtension.shared(
        builder -> builder.withRenderSettings(Parameters.of().with("chat", true)));
```

`withChat(show, clearHistory)` changes the chat for one scene only, see
[Helpers and Waits](Helpers-and-Waits#a-clean-scene).

## Input

Input is always injected as synthetic events. The toolkit never moves or grabs the cursor of your
operating system. GUI-scaled coordinates are used for every `x` and `y`.

| Command                 | What it does                                                     |
|-------------------------|------------------------------------------------------------------|
| `input.key`             | presses, releases or taps (`action`) a `key` or a `binding`      |
| `input.text`            | types text into the focused edit box; `submit` presses enter     |
| `input.mouse.move`      | moves the virtual cursor to `x`/`y` or by `dx`/`dy`              |
| `input.mouse.button`    | presses, releases or clicks `left`, `right` or `middle`          |
| `input.mouse.scroll`    | scrolls by `delta`                                               |
| `camera.look`           | turns to or by `yaw`/`pitch`, at a block (`lookAt`) or a point   |
| `camera.track`          | keeps the view on a block, a point or an entity while moving     |
| `control.player.move`   | holds `forward`, `strafe`, `jump`, `sneak`, `sprint` for `ticks` |
| `control.hotbar.select` | selects a hotbar slot                                            |
| `control.releaseAll`    | releases every held key and button and stops a camera turn       |
| `gui.click`             | clicks a widget or slot of the open screen                       |
| `gui.hover`             | moves the cursor onto a widget or slot                           |
| `gui.type`              | types into an edit box, optionally clearing it first             |
| `gui.drag`              | presses on one widget or slot and releases on another            |
| `gui.close`             | closes the open screen                                           |

### Keys and buttons

`holdTicks` releases a press after that many ticks, at most 600. A mouse button pressed in the
world without it is released after 100 ticks, so a forgotten release cannot keep it down. A press
on a screen stays down until its release.

`modifiers` adds `shift`, `ctrl`, `alt` or `super` to a key, and a `binding` on the left, right or
middle mouse button clicks that button. Without an open screen `f1`, `f2`, `f3`, `key.screenshot`
and `key.fullscreen` answer `POLICY_DENIED`, because the game reads them from the physical keyboard
only.

`input.mouse.button` with `x` and `y` needs an open screen. Without them in the world, left
attacks and right uses the held item on whatever the crosshair points at.

### Camera turns

`camera.look` with `ticks` (at most 600) spreads the turn over that many ticks, moves it in every
rendered frame and answers once it arrived. One request describes the whole turn; nothing has to
be sent while it runs.

| Parameter | Default       | Meaning                                                               |
|-----------|---------------|-----------------------------------------------------------------------|
| `easing`  | `ease_in_out` | `linear` turns at an even speed, `ease_in_out` speeds up and slows down |
| `path`    | `straight`    | `natural` turns like a hand, see below                                |

A `natural` turn lets yaw and pitch arrive at different times on a slightly bent way. The larger
of the two runs a little past the target, at most 2 degrees, and settles back, and a barely visible
tremor keeps it from looking machine-made. It still ends exactly on the target, and the same turn
replays the same curve on every take.

```json
{"type": "request", "id": "7", "command": "camera.look",
 "params": {"mode": "absolute", "yaw": 45, "pitch": 10, "ticks": 30, "path": "natural"}}
```

`camera.track` keeps the view on a target in every rendered frame while the player walks, so a
character can look at what it walks towards. It takes one of `lookAt` (with `face`),
`lookAtPoint` or `entity` (a UUID; the track ends when the entity unloads) and answers at once.

| Parameter        | Default | Meaning                                                      |
|------------------|---------|--------------------------------------------------------------|
| `smoothingTicks` | `6`     | how far the view lags behind the target, `0` locks onto it   |
| `durationTicks`  | `0`     | ends the track after that many ticks, `0` keeps it running   |
| `stop`           | `false` | ends the session's track                                     |

A track also ends with the next `camera.look` or `camera.track` of the same session,
`control.releaseAll`, the session closing or the world changing.

```json
{"type": "request", "id": "8", "command": "camera.track",
 "params": {"entity": "4f7c0a52-1d3e-4b8a-9b0e-2c5d6e7f8a90", "smoothingTicks": 8}}
```

### Widget targets

`gui.click` and `gui.hover` take `id`, `text`, `translationKey`, `role`, `slot` or `x` and `y`,
directly or in a `target` object. `gui.type` takes the same without `text`, which holds the text
to type. `index` picks one of several matches for `text`, `translationKey` or `role`. The id is the
only target that stays unique when several widgets carry the same text.

`onScreen` (also on `gui.drag`) names the screen the target was found on; another screen answers
`ASSERTION_FAILED` before any input reaches the client. `expectScreen` on `gui.click` names the
screen the click has to lead to, `none` for a closed screen.

### Gliding cursor moves

`input.mouse.move`, `gui.hover`, `gui.click` and `gui.drag` can glide the cursor instead of
jumping. The answer comes once the cursor has arrived.

| Parameter       | Values                   | What it does                                           |
|-----------------|--------------------------|--------------------------------------------------------|
| `durationTicks` | 0 to 200                 | Length of the glide.                                   |
| `easing`        | `linear`, `ease_in_out`  | Speed curve; defaults to the one matching the path.    |
| `path`          | `natural`, `straight`    | `natural` bends the glide like a hand would.           |

A natural path bends by up to 24 GUI pixels and draws the same curve for a repeated move; it eases
with `ease_in_out` by default, a straight one with `linear`. Without `durationTicks` and `path`,
`cursor_glide_ticks` and `cursor_path` of the runtime profile decide: 8 ticks along a natural path
for `movie`, a jump elsewhere. Such a default glide is dropped while no screen is open.

The next cursor action completes a running glide at once, and the end of the session or a world
change drops it.

`gui.drag` presses on `from` and releases on `to`. Both take the target fields of `gui.click`;
`x` and `y` in `to` drop on a free spot.

```java
CLIENT.gui()
    .drag(
        Parameters.of()
            .with("from", Parameters.of().with("slot", 0))
            .with("to", Parameters.of().with("slot", 9))
            .with("durationTicks", 10));
```

Next: [Configuration](Configuration).
