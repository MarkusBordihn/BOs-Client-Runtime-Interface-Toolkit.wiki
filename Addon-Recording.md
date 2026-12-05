# Recording with OBS

This page shows how to record a test run with OBS Studio, for example to watch a failed run
afterwards. The add-on adds the recording provider `obs`, which `recording.start`,
`recording.marker` and `recording.stop` drive like any other provider. A recording counts as
started or stopped only once OBS has confirmed it.

The recordings show the game as it ran, stutters included. For cinematic footage use ReplayMod
instead, see [What it is not](Addon#what-it-is-not).

You need OBS Studio 28 or newer, which ships the WebSocket server, running on the same computer as
Minecraft, and the core mod with the add-on (see [Add-on](Addon#installation)).

## Set up OBS

1. In OBS, open **Tools** -> **WebSocket Server Settings** and tick **Enable WebSocket server**.
   Note the **Server Port**, `4455` by default.
2. Tick **Enable Authentication** and copy the password from **Show Connect Info**.
3. Create a text file in `config/client_runtime_interface_toolkit/` of the game directory, for
   example `obs.password`, that holds only the password. Spaces and line breaks around it are
   ignored.
4. Add the connection to `config/client_runtime_interface_toolkit/toolkit.properties`:

   ```properties
   obs_websocket_url=ws://127.0.0.1:4455
   obs_websocket_password_file=obs.password
   ```

5. Restart the game; the keys are read when the toolkit starts.
6. With OBS running, send `recording.providers`. The `obs` entry reports `idle` once it is
   connected. While it reports `unavailable`, its `detail` names the reason, for example
   `OBS is not connected, start OBS with its WebSocket server enabled.` The add-on retries the
   connection on its own, first after 1 second, then with doubling waits up to 30 seconds.

## Settings

All keys live in `toolkit.properties`. Without `obs_websocket_url` the add-on offers no `obs`
provider.

| Key                           | Default | Meaning                                              |
|-------------------------------|---------|------------------------------------------------------|
| `obs_websocket_url`           | empty   | `ws://host:port` of the OBS WebSocket server.        |
| `obs_websocket_password_file` | empty   | Name of the password file in the toolkit folder.     |
| `obs_scene`                   | empty   | Record this scene instead of the toolkit scene.      |
| `obs_marker_text_source`      | empty   | Text source showing markers when `obs_scene` is set. |
| `obs_request_timeout_ms`      | `5000`  | How long the add-on waits for OBS, 500 to 9000 ms.   |

`obs_websocket_url` must start with `ws://` and hold a host and a port from 1 to 65535. The host
must be `127.0.0.1`, `localhost` or `::1`; an IPv6 host is written in brackets, `ws://[::1]:4455`.
A path, a query, a fragment or user information is refused.

The password file must sit directly in the toolkit folder; a name with `/`, `\` or `..` is refused.
A refused URL or password file name disables OBS with a warning in the log. A missing password file
is logged, and OBS is contacted without a password.

A value of `obs_request_timeout_ms` outside 500 to 9000, or not a whole number, is replaced by
`5000` with a warning. The upper bound stays below the core's 10 second recorder timeout, so the
reason OBS gives still reaches the caller.

## Recording a run

A recording belongs to a test run: `recording.start` needs an open run of the same session
(`run.begin`). The test runner opens one around every test, see
[Test Runner](Test-Runner#around-every-test). The recording stops when the session that started
it closes.

To record with OBS, pass `"provider": "obs"` to `recording.start`, or send `recording.select` with
`"provider": "obs"` once; every later `recording.start` without `provider` then records with OBS.
Without a selection, `recording.start` uses the built-in `screenshot` provider.

| Command            | Parameters                  | Extra answer fields                           |
|--------------------|-----------------------------|-----------------------------------------------|
| `recording.start`  | `provider`, `preset`        | `runId`, `providers`, `preset`, `displayMode` |
| `recording.marker` | `label`, 1 to 64 characters | `label`, `timecode`                           |
| `recording.stop`   | none                        | `outputPath`, the file OBS wrote              |

Both parameters of `recording.start` are optional. Every answer also holds the provider status:
`provider`, `state` (`idle`, `active` or `unavailable`), `markers` and `detail`.
`recording.stop` without a running recording only reports the status.

## Recording presets

OBS films the game window, so the toolkit sizes the window to a recording preset before the
recording starts and puts everything back once it ends.

| `recording_preset` | Window size | Recorded FPS | Game frame limit |
|--------------------|-------------|--------------|------------------|
| `test`             | 1280x720    | 30           | 30               |
| `1080p`            | 1920x1080   | 60           | 120              |
| `1440p`            | 2560x1440   | 60           | 120              |
| `2160p`            | 3840x2160   | 60           | 120              |
| `unchanged`        | as it is    | as in OBS    | as it is         |

`runtime_profile` picks the preset: `attended` and `movie` record at `1080p`, `test` and
`benchmark` at `test`, `observer` leaves everything `unchanged`, and `custom` reads
`recording_preset`. The `preset` parameter of `recording.start` overrides it for one recording.

A preset never exceeds the monitor. If the monitor the window is on is smaller in either
direction, `recording.start` is refused with the size it needed and the size it found. A preset
smaller than the monitor in both directions gives an ordinary window of exactly that size, kept
inside the monitor. A preset as large as the monitor follows `recording_display_mode`:

| `recording_display_mode` | Window                                                                   |
|--------------------------|--------------------------------------------------------------------------|
| `borderless` (default)   | A frameless window at the monitor's origin.                              |
| `fullscreen`             | Exclusive fullscreen if the monitor matches the preset, else borderless. |
| `windowed`               | Refuses the preset.                                                      |

A minimized window stops updating, so `recording.start` refuses OBS while the window is minimized,
also with `unchanged`. `window.set` with `windowed` or `maximized` shows it again; `window.set` is
refused while a preset holds the window.

While recording, the game frame limit is lowered to the value in the table if it was higher. The
GUI scale stays as it is; `render.settings.set` with `guiScale` changes it. When the recording
ends, the toolkit restores the window position, size, frame, maximized and fullscreen state and the
frame limit. A frame limit you changed yourself during the recording is kept.

## OBS profiles

For every preset the add-on keeps its own OBS profile:

| Preset  | OBS profile                                |
|---------|--------------------------------------------|
| `test`  | `Minecraft Toolkit Test Runner (1280x720)` |
| `1080p` | `Minecraft Toolkit 1080p (1920x1080)`      |
| `1440p` | `Minecraft Toolkit 1440p (2560x1440)`      |
| `2160p` | `Minecraft Toolkit 2160p (3840x2160)`      |

A missing profile is created from the active one and takes over its recording path and recording
encoder. On first use the add-on sets it to simple output mode with "Indistinguishable Quality,
Large File Size" and the NVENC preset P6, stereo audio at 48 kHz, and the format hybrid MP4 (OBS
30.2 and newer) or MKV. The `test` profile uses "High Quality, Medium File Size" and P5 instead. An
H.264 hardware encoder of NVENC, AMD or Apple is replaced by its HEVC counterpart; other encoders
stay as they are.

The profile is then marked with `ProfileVersion` in the section `[MinecraftToolkit]` of its
`basic.ini`. A marked profile keeps what you change in it, such as advanced output mode. Only an
add-on version with new defaults sets it up again.

Every recording sets the canvas and output resolution of the profile to the preset and its frame
rate to the recorded FPS.

OBS asks in a dialog to restart when a profile switch changes the audio sample rate or channels,
for example coming from a mono profile, and that dialog holds every request. The setup then fails
after `obs_request_timeout_ms` with `OBS did not confirm the setup of the recording within ... ms.
An open OBS dialog, such as its restart question, holds every request.` Start OBS with a stereo
48 kHz profile to avoid it.

## OBS scene collection

Preset recordings take place in the add-on's own scene collection `Minecraft Toolkit`, so your own
scenes are never touched.

On first use the add-on creates the collection with the scene `Minecraft Toolkit`, a Game Capture
`Minecraft Toolkit Game Capture` of the game window and a text source `Minecraft Toolkit Marker`
for the markers. A missing part is added again, nothing is deleted, and whatever else you add to
the collection is kept. Where OBS offers no Game Capture source (it exists on Windows), the add-on
logs `OBS offers no Game Capture, add a capture of the game window to scene Minecraft Toolkit
yourself.` Add a window capture to that scene by hand.

Before every preset recording the Game Capture is pointed at the running game again and unmuted,
since the game executable differs between launchers. It also records the game sound, so remove any
second game audio source from this collection, or the sound is recorded twice. OBS needs a few
seconds to hook into the game, so the first seconds of a recording can stay black. Every Game
Capture and Window Capture of the toolkit scene is fitted to the canvas as well, since OBS keeps
source sizes in canvas pixels. Other sources keep their position and size.

Once OBS reports the recording stopped, the add-on switches OBS back to the profile and the
collection that were open before. If the game is killed during a recording, OBS stays on the
toolkit profile and collection; switch back with the **Profile** and **Scene Collection** menus of
OBS.

While OBS streams, records or runs the virtual camera, a preset recording is refused, because a
profile or collection switch would interrupt that output. Stop it first or record with
`recording_preset=unchanged`.

To record one of your own scenes instead, set `obs_scene` and, for visible markers,
`obs_marker_text_source`. The add-on then switches the profile and the program scene inside your
open collection, fits no source, and switches both back after the recording. With
`recording_preset=unchanged` only the program scene is switched and restored.

## Markers

`recording.marker` with a `label` of 1 to 64 characters marks the current moment. The answer
carries `timecode`, the position in the recording as OBS reports it, for example `00:00:03.250`, or
`null` when OBS did not report one. A marker while nothing records is refused with `POLICY_DENIED`.

The label is shown in the video by `Minecraft Toolkit Marker` in the toolkit scene, or by
`obs_marker_text_source` with your own scene. Without a text source it is only in the answer.

A [timeline](Addon-Timeline#starting-with-the-recording) can send a marker on its tick 0, so cut
points in the video can be taken from its timing report.

## Recorder health

`addon.capture.stats` asks OBS how well it keeps up, so a stuttering video can be told apart from
a stuttering game. It works at any time, also without a world.

| Field                          | Meaning                                                         |
|--------------------------------|-----------------------------------------------------------------|
| `provider`                     | Always `obs`.                                                   |
| `state`                        | `idle`, `active` or `unavailable`, as in `recording.providers`. |
| `detail`                       | Why OBS is unavailable or did not answer, `null` otherwise.     |
| `activeFps`                    | Frames per second OBS renders right now.                        |
| `averageFrameRenderMillis`     | Time OBS needs to render one frame.                             |
| `renderSkippedFrames`          | Frames missed due to rendering lag, since OBS started.          |
| `renderTotalFrames`            | Frames rendered since OBS started.                              |
| `outputSkippedFrames`          | Frames skipped due to encoding lag, since OBS started.          |
| `outputTotalFrames`            | Frames encoded since OBS started.                               |
| `recordingRenderSkippedFrames` | Render skips since the last recording started, up to its stop.  |
| `recordingOutputSkippedFrames` | Encoder skips, counted the same way.                            |

Every number is `null` when OBS did not answer; the two `recording...` fields are also `null`
before the first recording. Without `obs_websocket_url` the command answers with `state`
`unavailable` and `detail` `OBS is not configured, set obs_websocket_url to use it.`

Rising `renderSkippedFrames` means the GPU is overloaded, rising `outputSkippedFrames` means the
encoder is.

At every stop the add-on writes the note `capture.stats` into the run's `notes.ndjson`, with
`outputPath`, `markers`, `renderSkippedFrames`, `renderTotalFrames`, `outputSkippedFrames` and
`outputTotalFrames`, counted from the start to the stop of the recording.

If OBS stops a recording without being asked, for example on a full disk, the add-on writes the
note `capture.interruption` into the run's evidence, reports the provider as `idle` with `detail`
`OBS stopped the recording of run <runId> on its own.`, and switches OBS back to the profile,
scene and collection that were open before.

## Example: a test with the runner

The runner opens a run around every test, so the test only starts and stops the recording.

```java
class DoorRecordingTest {

  @RegisterExtension
  static final GameClientExtension CLIENT =
      GameClientExtension.shared(
          builder ->
              builder
                  .withConfiguration("obs_websocket_url", "ws://127.0.0.1:4455")
                  .withConfiguration("obs_websocket_password_file", "obs.password")
                  .withWorld(WorldSetup.creative()));

  @AfterEach
  void stopTheRecording() {
    CLIENT.recording().stop();
  }

  @Test
  void theDoorOpensOnVideo() throws InterruptedException {
    RecordingStartResult started =
        CLIENT.recording().start(Parameters.of("provider", "obs").with("preset", "1080p"));
    Assertions.assertEquals("active", started.state(), started.toString());

    RecordingMarkerResult marked =
        CLIENT.recording().marker(Parameters.of("label", "door opens"));
    Assertions.assertTrue(marked.timecode().isPresent(), marked.toString());
    // ... open the door ...
    Thread.sleep(3_000);

    JsonValue health = CLIENT.run("addon.capture.stats");
    RecordingStopResult stopped = CLIENT.recording().stop();
    Assertions.assertEquals("idle", stopped.state(), stopped.toString());
    Assertions.assertTrue(stopped.outputPath().isPresent(), health.toString());
  }
}
```

`@AfterEach` stops the recording as well, so a failed assertion does not leave OBS recording.

The password file has to exist in the client's `config/client_runtime_interface_toolkit/` before
the client starts. The add-on's own OBS tests write it from a file outside the repository, see
`addon/gradle/client-test-runs.gradle`.

## Example: raw WebSocket messages

Any tool can do the same over the WebSocket, see [WebSocket API](WebSocket-API) for the
connection. Each line is one message; answers are shortened.

```json
{"type": "auth", "secret": "<secret from session.json>"}
{"type": "request", "id": "1", "command": "run.begin", "params": {"name": "door scene"}}
{"type": "request", "id": "2", "command": "recording.start",
 "params": {"provider": "obs", "preset": "1080p"}}
{"type": "request", "id": "3", "command": "recording.marker", "params": {"label": "door opens"}}
{"type": "request", "id": "4", "command": "addon.capture.stats"}
{"type": "request", "id": "5", "command": "recording.stop"}
{"type": "request", "id": "6", "command": "run.end",
 "params": {"status": "PASS", "keepEvidence": true}}
```

```json
{"id": "2", "type": "response", "command": "recording.start",
 "result": {"provider": "obs", "state": "active", "markers": 0, "detail": null,
            "runId": "...", "preset": "1080p", "displayMode": "windowed",
            "providers": ["screenshot", "obs"]}}
{"id": "3", "type": "response", "command": "recording.marker",
 "result": {"provider": "obs", "state": "active", "markers": 1, "detail": null,
            "label": "door opens", "timecode": "00:00:01.866"}}
{"id": "5", "type": "response", "command": "recording.stop",
 "result": {"provider": "obs", "state": "idle", "markers": 1, "detail": null,
            "outputPath": "C:/Users/me/Videos/2026-11-29 10-15-02.mp4"}}
```

`keepEvidence` keeps the evidence bundle with the `capture.stats` note for a passing run as well.

## Picture tips

Hide the HUD, crosshair, hand, chat or action bar with `render.settings.set` (see
[Render Settings and Input](Render-Settings-and-Input)) or with `renderSettings` and `chat` of a
[timeline](Addon-Timeline#clean-scene). [Camera paths](Addon-Camera#camera-paths) give moves that a
mouse cannot.

## Not supported: NVIDIA ShadowPlay

The NVIDIA app (ShadowPlay) offers no public interface to start or stop a recording, only hotkeys.
Those would need operating system input, and the toolkit never sends input outside the game.
