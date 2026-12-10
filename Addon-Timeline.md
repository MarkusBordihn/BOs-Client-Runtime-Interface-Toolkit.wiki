# Timeline

A timeline runs a scripted scene: up to 8 tracks side by side on one tick clock, for example a
camera path in one track and the player's clicks in another. Use it when a recording should show
the same scene on every run, see [Why a camera and a timeline](Addon#why-a-camera-and-a-timeline).

Each track runs its entries in order, and a slow command holds only its own track. A timeline needs
a loaded world, and only one runs at a time.

## A first timeline

```json
{"type": "request", "id": "1", "command": "addon.timeline.start",
 "params": {
   "name": "first",
   "tracks": [
     {"id": "camera", "entries": [
       {"command": "addon.camera.play", "params": {
         "keyframes": [{"position": {"x": -5.5, "y": 76, "z": 0.5}},
                       {"position": {"x": 6.5, "y": 76, "z": 0.5}}],
         "lookAt": {"x": 0.5, "y": 64, "z": 0.5},
         "durationTicks": 40}},
       {"waitTicks": 40}
     ]},
     {"id": "actor", "entries": [
       {"command": "state.player.get", "keepResult": true},
       {"waitTicks": 10},
       {"command": "input.key", "params": {"key": "space"}}
     ]}
   ]
 }}
```

Both tracks start on tick 0. The camera track starts the path and then waits 40 ticks for it to
finish. The actor track reads the player at once, waits 10 ticks and jumps. The timeline completes
once every track has run its last entry.

`addon.timeline.start` answers as soon as the timeline is accepted. Follow it with
`addon.timeline.await` or `addon.timeline.get`.

## Tracks and entries

A timeline has 1 to 8 tracks and at most 1024 entries over all tracks.

| Track field | Rules                                                              |
|-------------|--------------------------------------------------------------------|
| `id`        | Required. 1 to 32 characters of `a-z`, `0-9`, `_` and `-`. Unique. |
| `entries`   | Required. 1 to 512 entries.                                        |

Every entry holds exactly one of four kinds. A field that does not belong to that kind is refused.

| Kind        | Example                                            | What it does             |
|-------------|----------------------------------------------------|--------------------------|
| `command`   | `{"command": "input.key", "params": {"key": "e"}}` | Sends a toolkit command. |
| `waitTicks` | `{"waitTicks": 20}`                                | Waits 1 to 72000 ticks.  |
| `atTick`    | `{"atTick": 100}`                                  | Waits for a clock tick.  |
| `waitUntil` | `{"waitUntil": {"all": [{"screen": "none"}]}}`     | Waits for conditions.    |

A `command` entry sends any toolkit or add-on command with optional `params`, as if the session had
sent it. The track waits for the answer; a command that answers at once lets the next entry start
in the same tick. The parameters are checked when the entry runs, not when the timeline starts.

`waitTicks` counts from the tick the entry starts. `atTick` waits until the clock reaches a tick, 0
to 72000, counted from tick 0 of the timeline; if the clock is already past it, the track goes on
at once. Use `atTick` to line up entries of different tracks.

`waitUntil` takes conditions in the shape `wait.until` takes them, `all` or `any` with a list of
conditions, see [Helpers and Waits](Helpers-and-Waits); `"screen": "none"` means no screen is open.
The timeline sends it as `wait.until`, and checks the conditions when the timeline starts. The
entry's own `timeoutMillis`, next to `waitUntil`, is 1 to `wait_max_timeout_millis` (default
60000) and defaults to that maximum.

`command` and `waitUntil` entries take two more flags, both `false` by default:

| Flag                | Effect                                                                   |
|---------------------|--------------------------------------------------------------------------|
| `keepResult`        | Stores the answer in `entryResults` of `addon.timeline.get`.             |
| `continueOnFailure` | A failed entry stores its error in `entryErrors`, and the track goes on. |

Without `continueOnFailure`, a failed entry ends the whole timeline as `failed`; a `waitUntil`
that times out counts as failed.

## Starting a timeline

| Parameter        | Type    | Default | Meaning                                             |
|------------------|---------|---------|-----------------------------------------------------|
| `tracks`         | array   | -       | The tracks. Required unless `file` is given.        |
| `file`           | string  | -       | A timeline file. Required unless `tracks` is given. |
| `name`           | string  | none    | 1 to 64 characters, reported back in the state.     |
| `startRecording` | boolean | `false` | Starts the recording before tick 0.                 |
| `marker`         | string  | none    | Marker label sent on tick 0, 1 to 64 characters.    |
| `renderSettings` | object  | none    | Render settings applied before tick 0.              |
| `chat`           | string  | none    | `hidden`, `shown` or `shownClean`.                  |

Exactly one of `tracks` and `file` is required. A timeline that breaks a rule on this page is
refused with `INVALID_PARAMS`, the reason and the place, for example
`tracks[0].entries[2] needs exactly one of command, waitTicks, atTick, waitUntil.`

While a timeline is `starting`, `running` or `paused`, a second `addon.timeline.start` is refused
with `POLICY_DENIED`: `Timeline 3 is still running; cancel it before starting another.`

## Timelines from a file

A timeline you run often can live in
`config/client_runtime_interface_toolkit/timelines/<file>.json`:

```json
{"type": "request", "id": "2", "command": "addon.timeline.start",
 "params": {"file": "door-tour", "startRecording": true, "marker": "take 1"}}
```

`file` is the file name without `.json`: 1 to 64 characters of `a-z`, `0-9`, `_` and `-`. The file
holds one JSON object with the fields `tracks` (required), `name`, `renderSettings` and `chat`, up
to 1 MiB and nested up to 64 levels. Any other field, also `marker` or `startRecording`, is refused
as unknown; pass those as parameters. `renderSettings` or `chat` given as parameters replace both
of the file. The name comes from the `name` parameter, else from the file's `name`, else the file
name. The file is read on every start, so an edit needs no restart.

A broken file is refused with its name and the reason, for example
`Timeline file door-tour.json is not valid JSON: ...` or
`There is no timeline file door-tour.json in the timelines folder.`

## Following a timeline

`addon.timeline.get` reports the last timeline started. It stays readable after the end, until the
next start. Below is the [complete example](#complete-example) at tick 63, with the actor track
waiting for the answer of its `recording.marker` entry.

```json
{"timeline": {
  "timelineId": 4, "name": "door tour", "state": "running", "elapsedTicks": 63,
  "entryCount": 12, "completedEntries": 4, "progressPercent": 33, "detail": null,
  "tracks": [
    {"id": "camera", "entryIndex": 1, "entryCount": 2, "finished": false,
     "entryTicks": [0, 1], "entryMillis": [0, 51],
     "entryResults": [null, null], "entryErrors": [null, null]},
    {"id": "actor", "entryIndex": 3, "entryCount": 10, "finished": false,
     "entryTicks": [0, 40, 41, 61, null, null, null, null, null, null],
     "entryMillis": [0, 2003, 2052, 3051, null, null, null, null, null, null],
     "entryResults": [null, null, null, null, null, null, null, null, null, null],
     "entryErrors": [null, null, null, null, null, null, null, null, null, null]}
  ],
  "failure": null,
  "marker": {"provider": "obs", "state": "active", "markers": 1, "detail": null,
             "label": "take 1", "timecode": "00:00:00.033"}
}}
```

| Field              | Meaning                                                                  |
|--------------------|--------------------------------------------------------------------------|
| `state`            | `starting`, `running`, `paused`, `completed`, `cancelled` or `failed`.   |
| `elapsedTicks`     | Ticks of the clock since tick 0.                                         |
| `entryCount`       | Entries over all tracks.                                                 |
| `completedEntries` | Entries done over all tracks.                                            |
| `progressPercent`  | Share of completed entries, rounded down; counted in entries, not ticks. |
| `detail`           | Why the timeline ended; `null` while it runs and after it completed.     |
| `failure`          | `null`, or `track`, `entryIndex`, `command`, `code` and `message`.       |
| `marker`           | The answer of the `marker` parameter, `null` until it answered.          |

Per track:

| Field          | Meaning                                                                     |
|----------------|-----------------------------------------------------------------------------|
| `entryIndex`   | The entry running now; equal to `entryCount` once the track finished.       |
| `finished`     | `true` once the track ran its last entry.                                   |
| `entryTicks`   | The tick each entry started at, `null` before it started.                   |
| `entryMillis`  | The milliseconds since tick 0 each entry started at, `null` before.         |
| `entryResults` | The answer of each entry with `keepResult`, `null` otherwise.               |
| `entryErrors`  | `code`, `message` and `data` of each failed entry with `continueOnFailure`. |

`failure.track` and `failure.entryIndex` are `null` when the failure did not come from an entry,
for example when the recording did not start.

`addon.timeline.await` answers once the last timeline completed, failed or was cancelled, with the
same `timeline` object. It answers at once when the timeline already ended or none was started.
Its `timeoutMillis` is 1 to `wait_max_timeout_millis` and defaults to that maximum. After it the
command fails with `TIMEOUT`, for example `Timeline 4 was still running after 60000 ms.`, and the
timeline runs on; send it again for a longer wait.

## Pause, resume and cancel

| Command                 | Answer                  | Effect                                      |
|-------------------------|-------------------------|---------------------------------------------|
| `addon.timeline.pause`  | `paused`, `timeline`    | Holds the clock and the entries.            |
| `addon.timeline.resume` | `resumed`, `timeline`   | Lets a paused timeline go on from its tick. |
| `addon.timeline.cancel` | `cancelled`, `timeline` | Ends the timeline as `cancelled`.           |

The flag is `false` when there was nothing to pause, resume or cancel.

A pause holds only the timeline itself: a camera path started before the pause keeps moving, a
pending `waitUntil` keeps counting toward its timeout, and held input stays held.

`addon.timeline.cancel` returns the view to the player if a camera entry ran, releases all held
input and resets the timeline's render settings. A failed timeline and a run that ends with a
status other than `PASS` do the same.

## The clock and the game

The clock advances one step per client tick and stops while the game is paused, for example by the
pause menu or the vanilla options. A screen that does not pause the game, such as the inventory,
lets it run on. A [camera path](Addon-Camera#camera-paths) uses the same clock.

A timeline can run for at most 72000 ticks (one hour at 20 ticks per second); after that it fails
with `TIMEOUT`.

## Starting with the recording

With `"startRecording": true` the timeline sends `recording.start` first and stays in the state
`starting` until the recording is active. Only then does it run tick 0.

`recording.start` is sent without parameters, so it records with the provider picked by
`recording.select` (the built-in `screenshot` provider without a selection) and the configured
`recording_preset`. Send `recording.select` with `"provider": "obs"` first to record with OBS, see
[Recording](Addon-Recording#recording-a-run). Like every `recording.start`, it needs an open run of
the session. If the recording does not start, the timeline fails with the reason. Cancelling the
timeline, also while it is `starting`, does not stop the recording; send `recording.stop`.

`"marker": "take 1"` sends `recording.marker` with that label on tick 0. The tracks do not wait
for it, but the timeline completes only once it has answered. Its answer, with the `timecode` of
tick 0, appears as `marker` in the state. A refused marker, for example while nothing records,
fails the timeline. `entryMillis` counts from the same tick 0, so a cut point in the video is the
marker's timecode plus the `entryMillis` of an entry.

A track can also start, mark and stop a recording with `command` entries.

## Clean scene

`renderSettings` takes the same keys as `render.settings.set`, see
[Render Settings and Input](Render-Settings-and-Input). They are checked when the timeline starts
and applied before tick 0 and before `startRecording`.

```json
{"renderSettings": {"hud": false, "pointer": true}, "chat": "shownClean"}
```

`chat` is a shortcut for the `chat` render setting:

| Value        | Effect                                                                  |
|--------------|-------------------------------------------------------------------------|
| `hidden`     | Hides the chat.                                                         |
| `shown`      | Shows the chat, with the lines from before the timeline.                |
| `shownClean` | Sends `chat.clear` first, so no message from before the timeline shows. |

Setting the chat both with `chat` and with `renderSettings.chat` is refused.

Once the timeline completes, fails or is cancelled, the keys it set go back to their defaults with
`render.settings.reset`. Render settings that a `command` entry sets are not reset.

## Refused commands

A `command` entry can run nearly every command. These are refused when the timeline starts,
because they would change the session, the run or the world the timeline runs in:

| Refused                                                   | Instead                                   |
|-----------------------------------------------------------|-------------------------------------------|
| `wait.until`                                              | a `waitUntil` entry                       |
| `run.begin`, `run.end`                                    | open and end the run outside the timeline |
| `session.label`, `session.rotate`                         |                                           |
| `events.subscribe`, `events.unsubscribe`                  |                                           |
| `companion.subscribe`                                     |                                           |
| `browser.pair`, `browser.revoke`                          |                                           |
| `world.create`, `world.open`, `world.join`, `world.leave` |                                           |
| `client.quit`                                             |                                           |
| every `addon.timeline.*` command                          |                                           |

`run.checkpoint`, `recording.start`, `recording.marker` and `recording.stop` are allowed. Every
entry goes through the access policy, counts against the session's
[request limits](Configuration#request-limits) and is logged in the run's actions, as if the
session had sent it.

## When a timeline ends early

These end a timeline as `cancelled`:

| Cause                                | `detail`                                        |
|--------------------------------------|-------------------------------------------------|
| `addon.timeline.cancel`              | `The timeline was cancelled.`                   |
| Its session closed                   | `The session that started the timeline closed.` |
| The run ended as `FAIL` or `ABORTED` | `The run ended with status FAIL.`               |
| The toolkit stopped                  | `The toolkit stopped.`                          |

These end it as `failed`, with `failure` set and its message in `detail`:

- an entry failed without `continueOnFailure`,
- applying `renderSettings` or `chat`, `startRecording` or the `marker` failed,
- the timeline ran more than 72000 ticks: `The timeline ran longer than 72000 ticks.`

A failing timeline ends only itself. The session and the next `addon.timeline.start` work as
before.

## Complete example

A file `config/client_runtime_interface_toolkit/timelines/door-tour.json`. The camera flies past
the house and keeps facing the door. The actor opens the door at tick 40, looks into the inventory
and closes it again.

```json
{
  "name": "door tour",
  "chat": "hidden",
  "renderSettings": {"hud": false, "pointer": true},
  "tracks": [
    {
      "id": "camera",
      "entries": [
        {
          "command": "addon.camera.play",
          "params": {
            "keyframes": [
              {"position": {"x": -8.5, "y": 68, "z": -6.5}},
              {"position": {"x": 0.5, "y": 70, "z": -9.5}},
              {"position": {"x": 8.5, "y": 68, "z": -6.5}}
            ],
            "lookAt": {"x": 0.5, "y": 65, "z": 0.5},
            "durationTicks": 120,
            "holdAfterTicks": 20,
            "easing": "ease_in_out",
            "showPlayer": true
          }
        },
        {"waitTicks": 140}
      ]
    },
    {
      "id": "actor",
      "entries": [
        {"atTick": 40},
        {"command": "input.mouse.button", "params": {"button": "right", "action": "click"}},
        {"waitTicks": 20},
        {"command": "recording.marker", "params": {"label": "door open"}},
        {"command": "input.key", "params": {"key": "e"}},
        {"waitUntil": {"all": [{"screen": "minecraft:inventory"}]}, "timeoutMillis": 5000},
        {"command": "state.screen.get", "keepResult": true},
        {"waitTicks": 20},
        {"command": "input.key", "params": {"key": "escape"}},
        {"waitUntil": {"all": [{"screen": "none"}]}, "timeoutMillis": 5000}
      ]
    }
  ]
}
```

The test selects OBS, starts the timeline with the recording and waits for the end:

```java
@Test
void doorTour() {
  CLIENT.recording().select(Parameters.of("provider", "obs"));
  CLIENT.run(
      "addon.timeline.start",
      Parameters.of("file", "door-tour").with("startRecording", true).with("marker", "take 1"));

  JsonValue timeline =
      CLIENT
          .run("addon.timeline.await", Parameters.of().with("timeoutMillis", 30_000))
          .get("timeline");
  RecordingStopResult stopped = CLIENT.recording().stop();

  Assertions.assertEquals("completed", timeline.string("state"), timeline.toString());
  Assertions.assertTrue(stopped.outputPath().isPresent(), stopped.toString());
}

@AfterEach
void cleanUp() {
  CLIENT.run("addon.timeline.cancel");
  CLIENT.run("addon.camera.release");
  CLIENT.recording().stop();
}
```

A completed timeline leaves the view on the last keyframe, so `addon.camera.release` in
`@AfterEach` gives it back to the player.
