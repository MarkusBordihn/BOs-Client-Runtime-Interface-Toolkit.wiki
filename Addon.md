# Add-on

The Client Runtime Interface Toolkit Add-on is an optional second mod for tests that a screenshot
cannot explain. It records test runs with OBS, films them from a camera of its own and plays
scripted scenes. Most tests never need it.

- [Recording](Addon-Recording): starts and stops OBS, sets markers and reports dropped frames.
- [Camera](Addon-Camera): shows the world from a view of its own, fixed, following an entity or
  moving along a path.
- [Timeline](Addon-Timeline): runs scripted scenes, for example a camera path in one track and the
  player's clicks in another, on one tick clock.

The add-on helps where a single picture shows too little, for example an NPC walking a route or a
menu that breaks only after a few clicks. That is why it lives in its own jar and is only installed
where it is needed. It registers its commands, capabilities and the `obs` recorder through the
toolkit's extension API, the same one any other mod can use.

The add-on is experimental. Command names and parameters may still change; check the
[Changelog](https://github.com/MarkusBordihn/BOs-Client-Runtime-Interface-Toolkit/blob/1.20.1/CHANGELOG.md)
for what a release contains.

## What the recordings are for

The add-on records tests so you can look at them afterwards:

- A failed run, to see what the client showed when it went wrong.
- A bug that only shows while something moves, which a screenshot does not catch.
- Two runs of the same test before and after a change, side by side.
- A video for an issue report, instead of describing the problem in words.

With the `movie` profile, a pointer and a click ring show on menus and other screens where the test
moved the mouse and clicked, see
[Render Settings and Input](Render-Settings-and-Input#pointer-and-cursor). A `recording.marker`
that the test sends at each important step lets you jump to that moment in the video.

## What it is not

The add-on is not a video production tool and does not replace
[ReplayMod](https://www.replaymod.com/) or a recording program, even though you can record any
scene with it. There is no render
optimization, no frame-by-frame rendering and no correction of dropped frames: OBS records the game
as it runs, stutters included. `addon.capture.stats` reports dropped frames, so a stuttering video
is not mistaken for a stuttering game. For cinematic footage, use ReplayMod or a dedicated
recording setup.

## Why a camera and a timeline

A fixed camera often shows the wrong thing in a test: an NPC walks out of the picture, or the player
stands in front of a wall and the view is blocked. The [camera](Addon-Camera) follows an entity or
moves along a path, and `addon.camera.check` lists the blocks in the way before you record. A
[timeline](Addon-Timeline) runs the camera, the player's input and the checks side by side on one
tick clock, so every run of a test plays the same scene on the same ticks and two recordings can be
compared.

## Installation

1. Install the core mod, Client Runtime Interface Toolkit. The add-on has a hard dependency on it.
2. Put the add-on jar for your loader into `mods/`:
   `client_runtime_interface_toolkit_addon-fabric-1.20.1-<version>.jar` or
   `client_runtime_interface_toolkit_addon-forge-1.20.1-<version>.jar`.
3. Use the same version for core and add-on; the add-on is built against that core version.
4. Optional: set up OBS as described in [Recording](Addon-Recording#set-up-obs).

To build both yourself:

```shell
./gradlew -p core build
./gradlew -p addon build
```

Both builds end with `publishToMavenLocal`. Maven Local then holds the group
`de.markusbordihn.clientruntimeinterfacetoolkit.addon` with the artifacts
`client_runtime_interface_toolkit_addon-fabric-1.20.1` and
`client_runtime_interface_toolkit_addon-forge-1.20.1`. The client test Gradle plugin adds only the
core to a client test run; a mod that wants the add-on in its tests adds it to that run's runtime
classpath itself.

## Compatibility

| What                  | Supported                                                    |
|-----------------------|--------------------------------------------------------------|
| Minecraft             | Every version of the toolkit, see [Compatibility](Compatibility) |
| Java                  | The same as the toolkit: 17 on 1.20.1, 21 on 1.21.x, 25 on 26.x |
| Loaders               | Fabric, Forge and NeoForge; on 1.20.1 the Forge jar runs on NeoForge |
| Side                  | Client only                                                  |
| OBS                   | Optional, OBS 28 or newer with its built-in WebSocket server |
| Camera                | Singleplayer only                                            |
| Timeline              | Needs a loaded world, singleplayer or multiplayer            |
| `addon.capture.stats` | Works anywhere, also at the title screen                     |

Camera and timeline work without OBS.

## Commands and capabilities

All add-on commands start with `addon.`. `contract.get` and `GET /api/v1/contract` list them with
every field, like the core commands (see [WebSocket API](WebSocket-API)).

| Capability       | Commands                                                              |
|------------------|-----------------------------------------------------------------------|
| `addon.capture`  | `.stats`                                                              |
| `addon.camera`   | `.detach`, `.play`, `.check`, `.keyframe.capture`, `.release`, `.get` |
| `addon.timeline` | `.start`, `.get`, `.pause`, `.resume`, `.await`, `.cancel`            |

A command is the capability name plus the suffix, so `addon.camera` with `.play` is
`addon.camera.play`. `addon.camera` has version `1.1`, the other two `1.0`; all three are marked
experimental.

## Safety rules

The add-on adds no exception to the rules of the core. Every add-on command goes through the same
access policy and [request limits](Configuration#request-limits) as a core command. With
[`control_access=none`](Configuration#transport-and-security) the toolkit leaves out every add-on
command and capability, and OBS cannot record either, because `recording.start` is a control
command of the core.

OBS is only reached on a loopback address, and its password is read from a file, never from
`toolkit.properties` (see [Recording](Addon-Recording#settings)). The camera works in singleplayer
only, so it cannot look around a multiplayer server. A timeline entry runs as if the session had
sent it, and a timeline refuses commands that would change its session, run or world (see
[Timeline](Addon-Timeline#refused-commands)).

The view goes back to the player on `addon.camera.release`, when the session closes, when a run
ends without passing and when the toolkit stops. A cancelled or failed timeline also releases all
held input.
