# Camera

The add-on camera shows the world from a view of its own instead of the player's eyes. Use it when
the player's view would miss what a test is about, see
[Why a camera and a timeline](Addon#why-a-camera-and-a-timeline). The player stays where it is and
can still be moved by input; only the picture changes.

| Mode     | Started with                                  | What it does                          |
|----------|-----------------------------------------------|---------------------------------------|
| `fixed`  | `addon.camera.detach`                         | Holds one position, yaw and pitch.    |
| `follow` | `addon.camera.detach` with `"mode": "follow"` | Keeps an offset from a moving entity. |
| `path`   | `addon.camera.play`                           | Moves along keyframes over ticks.     |
| `path`   | `addon.camera.move`                           | Moves around a target with presets.   |

The camera commands work in singleplayer only and need a loaded world. Positions are world
coordinates as the numbers `x`, `y` and `z`, fractions included, and mean the eye of the camera.
Every keyframe, view position and target point must be inside a loaded chunk, or the command is
refused with `The position <x>, <y>, <z> is outside the loaded chunks.`

Angles are in degrees. `yaw` `0` faces south, `90` west, `180` north and `-90` east. `pitch` goes
from `-90` (straight up) to `90` (straight down); a value outside is refused.

## Fixed view

```json
{"type": "request", "id": "1", "command": "addon.camera.detach",
 "params": {"position": {"x": 10.5, "y": 80.0, "z": -4.5}, "yaw": 45, "pitch": 30}}
```

| Parameter    | Type    | Default | Meaning                                                   |
|--------------|---------|---------|-----------------------------------------------------------|
| `mode`       | string  | `fixed` | `fixed` or `follow`. `path` is refused.                   |
| `position`   | object  | -       | Required for `fixed`: the eye position.                   |
| `yaw`        | number  | `0`     | Ignored when `lookAt` is set.                             |
| `pitch`      | number  | `0`     | Ignored when `lookAt` is set.                             |
| `lookAt`     | object  | none    | A point or an entity the view keeps facing, see below.    |
| `showPlayer` | boolean | `false` | Draws the player in the view.                             |

A new `detach` replaces the current view and cancels a running path.

## Facing a point or an entity

`lookAt` turns the view to a target in every frame and overrides `yaw` and `pitch`. It takes a
point, an entity or an entity with a scoreboard tag:

```json
{"lookAt": {"x": 0.5, "y": 64.0, "z": 0.5}}
{"lookAt": {"entity": "3f1c2a9e-5b7d-4c11-9a0e-2d6f8b4e7c10", "anchor": "center"}}
{"lookAt": {"tag": "hero"}}
```

| Field         | Default | Meaning                                                               |
|---------------|---------|-----------------------------------------------------------------------|
| `x`, `y`, `z` | -       | A point in the world.                                                 |
| `entity`      | -       | The UUID of an entity the client has loaded.                          |
| `tag`         | -       | A scoreboard tag, as `/tag` adds it, instead of `entity`.             |
| `anchor`      | `eyes`  | `eyes` faces the entity's eye height, `center` the middle of its box. |

The entity must be loaded when the command starts, or it is refused with
`No entity <uuid> is loaded near the player.` If it disappears later, the view holds its last
known position and `targetLost` in the state turns `true` until the entity is back.

A `tag` is looked up once, when the command starts: exactly one loaded entity in the player's
dimension must carry it, otherwise the command is refused with `INVALID_PARAMS`. Scoreboard tags
only exist on the server, so this works in singleplayer worlds, where the camera runs anyway. Tag
the entity in the scene setup, for example with `/tag @e[type=zombie,limit=1,sort=nearest] add
hero`.

With the test runner:

```java
static Parameters positionOf(double x, double y, double z) {
  return Parameters.of().with("x", x).with("y", y).with("z", z);
}

Position standing = CLIENT.state().playerGet().player().orElseThrow().position();
UUID cow =
    CLIENT.spawnEntity("minecraft:cow", standing.x() + 4, standing.y(), standing.z(), true);
CLIENT.run(
    "addon.camera.detach",
    Parameters.of()
        .with("position", positionOf(standing.x(), standing.y() + 3, standing.z()))
        .with("lookAt", Parameters.of().with("entity", cow.toString()).with("anchor", "center")));
```

## Follow mode

With `"mode": "follow"` the view keeps a fixed offset from an entity and moves with it:

```json
{"type": "request", "id": "2", "command": "addon.camera.detach",
 "params": {"mode": "follow", "entity": "3f1c2a9e-5b7d-4c11-9a0e-2d6f8b4e7c10",
            "offset": {"x": 0, "y": 2, "z": -5}, "smoothingTicks": 10}}
```

| Parameter            | Type    | Default | Meaning                                                           |
|----------------------|---------|---------|-------------------------------------------------------------------|
| `entity`             | string  | -       | The UUID of a loaded entity to follow; this or `tag`.             |
| `tag`                | string  | -       | A scoreboard tag carried by exactly one entity; this or `entity`. |
| `offset`             | object  | -       | Required: `x`, `y` and `z` added to the anchor point.             |
| `offsetSpace`        | string  | `world` | `world`, `body` or `head`, see below.                             |
| `anchor`             | string  | `eyes`  | `eyes` or `center`, the point the offset starts from.             |
| `smoothingTicks`     | integer | `0`     | `0` to `200`: how many ticks the view trails the entity.          |
| `lookSmoothingTicks` | integer | `0`     | `0` to `200`: how many ticks the direction trails.                |
| `avoidBlocks`        | boolean | `false` | Keeps the view in front of blocks, see below.                     |
| `lookAt`             | object  | none    | What the view faces; without it, the followed entity.             |
| `showPlayer`         | boolean | `false` | Draws the player in the view.                                     |

With `offsetSpace` `world` the offset is in world axes: `"z": -5` is always 5 blocks to the north,
whichever way the entity turns. With `body` or `head` the offset turns with the entity's body or
head, like `^ ^ ^` in commands: `x` is to its left, `y` up and `z` forward. `"z": -5` is then a
chase camera 5 blocks behind it, `{"x": -1, "y": 0.5, "z": -2}` an over-the-shoulder view. `body`
turns calmer than `head`, which follows every glance. `yaw` and `pitch` are not used; the view
faces `lookAt` or the followed entity.

With `smoothingTicks` `0` the view sticks to the entity. A higher value moves it part of the way
every tick, so it lags behind and comes to rest after a stop. If the followed entity disappears,
the view stays at its last position and `targetLost` turns `true`.

`lookSmoothingTicks` does the same for the direction: with `0` the view faces its target in every
frame, a higher value lets it turn after a fast move instead of snapping.

With `avoidBlocks` the view moves closer to the anchor point when blocks stand between them, like
the vanilla third person view, and back out once the way is clear. Without it, the view can end
up inside or behind a wall.

## Camera paths

`addon.camera.play` moves the view along keyframes:

```json
{"type": "request", "id": "3", "command": "addon.camera.play",
 "params": {
   "keyframes": [
     {"position": {"x": 0.5, "y": 72, "z": -10.5}, "yaw": 0, "pitch": 20},
     {"position": {"x": 10.5, "y": 75, "z": 0.5}, "yaw": 90, "pitch": 35},
     {"position": {"x": 0.5, "y": 78, "z": 10.5}, "yaw": 180, "pitch": 45}
   ],
   "durationTicks": 100,
   "holdBeforeTicks": 20,
   "holdAfterTicks": 20,
   "easing": "ease_in_out"
 }}
```

| Parameter         | Type    | Default  | Meaning                                              |
|-------------------|---------|----------|------------------------------------------------------|
| `keyframes`       | array   | -        | Required: 2 to 64 keyframes.                         |
| `durationTicks`   | integer | -        | Required: 1 to 72000 ticks from first to last frame. |
| `holdBeforeTicks` | integer | `0`      | Ticks held on the first keyframe, 0 to 72000.        |
| `holdAfterTicks`  | integer | `0`      | Ticks held on the last keyframe, 0 to 72000.         |
| `easing`          | string  | `linear` | `linear` or `ease_in_out`.                           |
| `lookAt`          | object  | none     | A point or an entity every frame faces.              |
| `shake`           | number  | `0`      | 0 to 1, a handheld unrest on top of the path.        |
| `showPlayer`      | boolean | `false`  | Draws the player in the view.                        |

`shake` `1` sways the view by up to 1.5 degrees of yaw, 1 degree of pitch and 0.05 blocks. It is
the same on every take, so two recordings of one path match.

Each keyframe has a required `position` and, without `lookAt`, both `yaw` and `pitch`. A keyframe
sets `yaw` and `pitch` together or neither; with `lookAt` they are ignored. A `fov` parameter is
refused, the field of view stays the game's.

The keyframes are evenly spaced in time. With 3 keyframes, `durationTicks` 100 and `linear` easing,
the view passes the middle one 50 ticks after `holdBeforeTicks`. The view moves on a smooth curve
through all keyframes, not on straight lines between them, and a yaw change takes the short way:
from `170` to `-170` the view turns 20 degrees, not 340. `ease_in_out` starts and ends slowly over
the whole path; `linear` keeps one speed.

The path runs on game ticks and stops while the game is paused, for example by the pause menu.
Between ticks the view is interpolated, so it moves smoothly at any frame rate. After the path the
view stays on the last keyframe until `addon.camera.release` or the next `detach` or `play`. A new
`play` replaces a running path, which then ends as `cancelled`.

## Camera moves

`addon.camera.move` places the view around a target and moves it there in one request. The client
computes every frame; nothing is sent while the move runs. The move starts where the current view
stands, so the same request fits any scene:

```json
{"type": "request", "id": "4", "command": "addon.camera.move",
 "params": {
   "lookAt": {"entity": "6f1c2b4e-0000-4000-8000-00000000000a"},
   "presets": ["orbit", "crane"],
   "durationTicks": 120,
   "shake": 0.3
 }}
```

| Preset     | What it does                                                         |
|------------|----------------------------------------------------------------------|
| `orbit`    | Circles the target by 90 degrees.                                    |
| `push_in`  | Moves closer, to 40 % of the start distance.                         |
| `pull_out` | Starts at 40 % of the distance and moves back.                       |
| `truck`    | Slides sideways past the target, half the distance to each side.     |
| `crane`    | Rises by 4 blocks.                                                   |
| `flyover`  | Sweeps in from 16 blocks higher, 2.5 times farther and 60 degrees off. |
| `hover`    | Bobs up and down by 0.15 blocks every 80 ticks.                      |

Presets combine in the given order: `["orbit", "push_in"]` circles while moving closer. Four ranges
refine them, each an object with `from` and either `to` or `by`:

| Range      | Meaning                                                    | Start                          |
|------------|------------------------------------------------------------|--------------------------------|
| `angle`    | The yaw the camera faces the target with.                  | Where the view stands now.     |
| `distance` | Horizontal blocks from the target, 0.5 to 256.             | The view's distance, 2 to 12.  |
| `height`   | Blocks above the target.                                   | The view's height, -2 to 8.    |
| `side`     | Blocks to the right of the line towards the target.        | `0`                            |

A lone `from` keeps what the presets change: `"presets": ["orbit"]` with `"angle": {"from": 0}`
starts north of the target and turns to `90`. `"distance": {"by": -2}` moves 2 blocks closer.

| Parameter         | Type    | Default       | Meaning                                                  |
|-------------------|---------|---------------|----------------------------------------------------------|
| `lookAt`          | object  | -             | Required: the target, a point or an entity as for `play`. |
| `presets`         | array   | none          | Up to 8 preset names.                                    |
| `durationTicks`   | integer | -             | Required: 1 to 72000 ticks.                              |
| `holdBeforeTicks` | integer | `0`           | Ticks held on the start pose.                            |
| `holdAfterTicks`  | integer | `0`           | Ticks held on the end pose.                              |
| `easing`          | string  | `ease_in_out` | `linear` or `ease_in_out`.                               |
| `look`            | string  | `target`      | `target` keeps facing the target, `fixed` the start yaw. |
| `bob`             | object  | none          | `amplitude` 0 to 4 blocks, `periodTicks`, `axis`.        |
| `shake`           | number  | `0`           | As for `play`.                                           |
| `showPlayer`      | boolean | `false`       | Draws the player in the view.                            |
| `dryRun`          | boolean | `false`       | Answers the poses without moving the view.               |

`bob` takes `periodTicks` from 4 to 2400 (default 80) and `axis` `vertical` or `sideways` (default
`vertical`), and replaces the `hover` preset. The answer is the camera state of `play` plus `from`
and `to`, the start and end pose as keyframes without bob and shake; `play` takes them as they are.
With an entity target, `to` is computed for where the entity stands when the move starts. A move is a
path: `addon.camera.state` reports it, `release` and a new `play` or `move` cancel it, and it stops
while the game is paused.

## Checking a clear sight

`addon.camera.check` takes a path like `addon.camera.play` and lists the blocks between the camera
and its target without moving the view. Use it before a recording to find a wall, a cobweb or a
lantern in the shot.

```json
{"type": "request", "id": "4", "command": "addon.camera.check",
 "params": {
   "keyframes": [{"position": {"x": 0.5, "y": 64.5, "z": 0.5}},
                 {"position": {"x": 0.5, "y": 66.5, "z": 0.5}}],
   "lookAt": {"x": 8.5, "y": 65.5, "z": 0.5},
   "durationTicks": 40,
   "samples": 5
 }}
```

It takes `keyframes`, `durationTicks`, `holdBeforeTicks`, `holdAfterTicks` and `easing` as
`addon.camera.play` does, plus:

| Parameter | Default | Meaning                                                         |
|-----------|---------|-----------------------------------------------------------------|
| `lookAt`  | -       | Required. An entity is taken where it is now.                   |
| `samples` | `20`    | `2` to `200` ticks checked from the first to the last keyframe. |

```json
{"blockedSamples": 1,
 "samples": [
   {"tick": 0.0, "position": {"x": 0.5, "y": 64.5, "z": 0.5},
    "blocks": [{"x": 4, "y": 64, "z": 0, "block": "minecraft:cobweb"}]},
   {"tick": 10.0, "position": {"x": 0.5, "y": 64.91, "z": 0.5}, "blocks": []}
 ]}
```

`blockedSamples` counts the samples with at least one block. Each sample has its `tick`, the eye
`position` and the `blocks` whose outline the sight line crosses, nearest first. Because blocks
count by their outline, thin blocks such as cobwebs, lanterns and fences are listed; fluids and the
block the target is in are not. The samples are evenly spaced from the first to the last keyframe;
the holds add no samples.

## Keyframes from the game

`addon.camera.keyframe.capture` reports the player's eye position and view direction in the shape
a keyframe takes. Fly to a spot, capture it and paste it into a path. Nothing is stored.

```json
{"type": "request", "id": "5", "command": "addon.camera.keyframe.capture"}
```

```json
{"position": {"x": 12.31, "y": 71.62, "z": -3.05}, "yaw": 132.4, "pitch": 18.9}
```

## The player and the HUD

The detached view hides the player by default, so a camera behind the player does not look into
its back. `"showPlayer": true` on `detach` or `play` draws the player like the third person view,
for example to film it walking. The name tag stays hidden either way. On Forge a hidden player
still casts its shadow, because Forge draws the shadow after the event the add-on uses to hide the
player.

The view never shows the player's hand. The HUD, such as the hotbar and the experience bar, stays
visible; `render.settings.set` with `"hud": false` hides it, see
[Render Settings and Input](Render-Settings-and-Input).

## Reading the state

`addon.camera.get` reports the view and the last path; `detach` and `play` answer in the same
shape.

```json
{"detached": true, "mode": "path",
 "position": {"x": 5.2, "y": 74.1, "z": -2.9}, "yaw": 61.0, "pitch": 28.3,
 "showPlayer": false, "targetLost": false,
 "path": {"pathId": 3, "state": "running", "elapsedTicks": 42, "durationTicks": 140,
          "detail": null}}
```

| Field                      | Meaning                                                        |
|----------------------------|----------------------------------------------------------------|
| `detached`                 | `false` while the view follows the player's eyes.              |
| `mode`                     | `fixed`, `follow` or `path`; `null` when not detached.         |
| `position`, `yaw`, `pitch` | Where the view is; `null` when not detached.                   |
| `showPlayer`               | Whether the player is drawn; `null` when not detached.         |
| `targetLost`               | `true` while the entity of `lookAt` or `follow` is not loaded. |
| `path`                     | The last path played, kept until the next `play`; else `null`. |

`path.state` is `running`, `completed`, `cancelled` or `failed`. `path.durationTicks` includes both
holds. `path.detail` says why a path ended early, for example `Another path replaced it.`,
`A fixed view replaced the path.` or `The view was returned to the player.`

## Returning the view

`addon.camera.release` gives the view back to the player's eyes and answers `{"released": true}`,
or `false` when the view already followed the player. A running path ends as `cancelled`.

The view also returns to the player by itself when the session that placed it closes, when a run
of that session ends with a status other than `PASS`, and when the toolkit stops. It returns as
well when the world is left, another mod takes over the view, or the chunk at the view unloads; a
running path then ends as `failed` with the reason in `detail`.

A test should still release the view in `@AfterEach`, so the next test starts with the normal
view:

```java
@AfterEach
void releaseTheView() {
  CLIENT.run("addon.camera.release");
}
```

To move the camera together with other actions in one scene, put the camera commands into a
[timeline](Addon-Timeline).

## Errors

| Code                     | When                                                                       |
|--------------------------|----------------------------------------------------------------------------|
| `INVALID_PARAMS`         | A missing or wrong parameter, or a position or entity that is not loaded.  |
|                          | Also when no or more than one entity carries a `tag`.                      |
| `POLICY_DENIED`          | Not in singleplayer, or no world is loaded.                                |
| `CAPABILITY_UNAVAILABLE` | The world was left before the command ran on the client tick.              |
| `QUEUE_FULL`             | The client tick task queue is full.                                        |
| `TIMEOUT`                | The camera was not placed before the deadline.                             |
