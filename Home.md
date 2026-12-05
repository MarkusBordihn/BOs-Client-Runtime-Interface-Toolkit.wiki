# Client Runtime Interface Toolkit

The **Client Runtime Interface Toolkit** lets JUnit 5 tests drive a real Minecraft client: open
screens, click buttons, spawn entities, check what is shown and take screenshots. Think of Selenium
or Playwright, but for Minecraft screens, widgets and rendering.

It is used for regression tests after every change, for reproducing bug reports step by step, and
with the add-on for recording test runs to watch them later. It works on your own computer only,
and on a multiplayer server only when that server agrees. [Why this toolkit exists](Why-This-Toolkit)
tells the story behind it and what it is not.

The examples use Minecraft 1.20.1. On another version, replace `1.20.1` in the artifact names; the
API is the same unless a page says otherwise.

## Testing your mod

- [Getting Started](Getting-Started): add the toolkit to your mod and write the first test.
- [Examples](Examples): how Easy NPC and Easy Mob Farm set up and write their client tests.
- [Test Runner](Test-Runner): how the runner starts the client, what it does around every test and
  what a run leaves behind.
- [Helpers and Waits](Helpers-and-Waits): helpers for common steps, locators and `Until`
  conditions.
- [Screenshots and Layout Checks](Screenshots-and-Layout-Checks): screenshot names, PNG metadata,
  item renders and layout checks.
- [Render Settings and Input](Render-Settings-and-Input): HUD, chat, pointer, GUI scale and gliding
  cursor moves.

## Setup

- [Configuration](Configuration): `toolkit.properties`, runtime profiles and request limits.
- [Multiplayer](Multiplayer): testing on multiplayer servers and how a server consents.
- [Compatibility](Compatibility): supported versions and loaders, and what is stable.

## Add-on

- [Overview](Addon): what the optional add-on adds and how to install it.
- [Recording](Addon-Recording): recording test sessions with OBS.
- [Camera](Addon-Camera): fixed views, follow mode and camera paths.
- [Timeline](Addon-Timeline): scripted scenes with parallel tracks.

## Own tools

- [WebSocket API](WebSocket-API): connect your own tool without the test runner.
