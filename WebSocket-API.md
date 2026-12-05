# WebSocket API

This page describes the wire protocol of the game client, for a tool written in any language. The
Java test runner is one client of this API, and any other tool can use it the same way.

The game client binds a WebSocket on a loopback address only. It answers commands about its own
state (player, world, inventory, target, the open screen), pushes events, injects synthetic input
and takes screenshots.

## Endpoints

```text
ws://127.0.0.1:<port>/api/v1/ws                     WebSocket, all commands and events
GET http://127.0.0.1:<port>/api/v1/status           the same JSON as status.get
GET http://127.0.0.1:<port>/api/v1/contract         every command, field and error code
GET http://127.0.0.1:<port>/api/v1/evidence/<file>  a file a run wrote
```

The HTTP endpoints answer `GET` only and need the header `Authorization: Bearer <secret>`.
`/api/v1/contract?capability=<id>` keeps only the commands of one capability. All HTTP requests
share one rate limit, see [Configuration](Configuration#request-limits).

The evidence path is relative to the evidence directory and never leaves it, so a tool on another
machine needs no shared file system. A run's files start with the run directory, the last segment
of the `evidencePath` that `run.end` answers: `/api/v1/evidence/<run directory>/run.json`. A
screenshot taken with `transfer=file` answers its own URL. A file larger than
`max_binary_frame_bytes` answers `PAYLOAD_TOO_LARGE`.

## session.json

The client writes `config/client_runtime_interface_toolkit/session.json` when the interface
starts. Only the owner of the game process can read it.

| Field              | Content                                                        |
|--------------------|----------------------------------------------------------------|
| `schemaVersion`    | `1`. Refuse a version you do not know.                         |
| `apiVersion`       | `1`                                                            |
| `toolkitVersion`   | Version of the mod                                             |
| `minecraftVersion` | Version of the game                                            |
| `loader`           | Loader name, such as `fabric` or `forge`                       |
| `port`             | The bound port                                                 |
| `secret`           | The session secret                                             |
| `pid`              | Process id of the client                                       |
| `startedAt`        | ISO 8601 time the file was written                             |
| `paths`            | Absolute `game`, `config` and `evidence` directories           |

Read the port and the secret from this file instead of assuming them. The port is `25599` unless
`port` in `toolkit.properties` says otherwise; `port=0` takes a free port. The secret is new on
every client start and changes with `session.rotate`, so a tool reads the file again after a
restart or an `UNAUTHORIZED` answer. Read the directories from `paths` instead of deriving them
from the game directory.

When the client stops, it writes `shutdown.json` next to it with `schemaVersion`,
`toolkitVersion`, `loader`, `pid`, `stoppedAt` and `reason`: `clientQuit`, `gameStop` or
`playerDisconnect`. A missing file after the process ended means the client crashed or was killed.
`playerDisconnect` means the player disconnected the toolkit while the game keeps running; it
accepts no connection until Minecraft restarts, so do not reconnect or wait for a new session.

## Authenticating

A session authenticates in one of two ways. It either sends `Authorization: Bearer <secret>` with
the WebSocket upgrade request, and the client answers `auth.ok` right after the handshake. Or it
sends an `auth` message as the first frame, within 5 seconds of the handshake:

```json
{"type": "auth", "secret": "<secret from session.json>"}
```

```json
{"type": "auth.ok", "sessionId": "<id>", "apiVersion": "1"}
```

A wrong secret answers an `UNAUTHORIZED` error. After 3 failures, or without authentication within
5 seconds, the client closes the connection. Before authentication a session may send 5 messages
per second, and every command except `browser.pair` answers `UNAUTHORIZED`. At most 8 sessions are
open at once; a ninth is closed with "Too many sessions."

A browser page needs its origin in `allowed_origins` to use the secret. Any other page can only
pair through `browser.pair`; it then authenticates with the token that pairing answers, and such a
session may only read the client.

`session.rotate` replaces the secret. The session that called it receives the new secret in that
answer and keeps its connection, and every other open session keeps working until it disconnects.
A new connection needs the new secret. The session file is rewritten, so a tool re-reads it
instead of caching the secret.

## Messages

Every text frame is one JSON object of at most 1 MiB. A request:

```json
{"type": "request", "id": "1", "command": "state.player.get", "params": {}}
```

`id` is an optional string and comes back in the answer. `params` may be left out. A success:

```json
{"id": "1", "type": "response", "command": "state.player.get", "result": {}}
```

A failure:

```json
{"id": "1", "type": "error", "command": "state.player.get",
 "error": {"code": "CAPABILITY_UNAVAILABLE", "message": "...", "data": {}}}
```

`data` is only present for some codes, for example `retryAfterMillis` on `RATE_LIMITED`. A
screenshot with `transfer=binary` answers the response and then one binary frame with the image.

Events arrive only after `events.subscribe` with `families` or single `events`:

```json
{"type": "event", "event": "screen.changed", "sequence": 42, "gameTick": 1200, "data": {}}
```

## Minimal example

Python with the `websockets` package, run from the game directory:

```python
import asyncio
import json
import pathlib

import websockets

session_file = pathlib.Path("config/client_runtime_interface_toolkit/session.json")
session = json.loads(session_file.read_text())


async def main():
    url = f"ws://127.0.0.1:{session['port']}/api/v1/ws"
    async with websockets.connect(url) as socket:
        await socket.send(json.dumps({"type": "auth", "secret": session["secret"]}))
        print(json.loads(await socket.recv()))
        await socket.send(json.dumps({"type": "request", "id": "1", "command": "status.get"}))
        print(json.loads(await socket.recv()))


asyncio.run(main())
```

The same status over HTTP:

```shell
curl -H "Authorization: Bearer <secret>" http://127.0.0.1:<port>/api/v1/status
```

## Error codes

| Code                     | HTTP | Meaning                                                        |
|--------------------------|------|----------------------------------------------------------------|
| `UNAUTHORIZED`           | 401  | No valid session secret.                                       |
| `RATE_LIMITED`           | 429  | Budget spent; `data.retryAfterMillis` says when to retry.      |
| `UNKNOWN_COMMAND`        | 404  | No handler for that command or path.                           |
| `INVALID_PARAMS`         | 400  | A parameter is missing, of the wrong type or out of range.     |
| `CAPABILITY_UNAVAILABLE` | 503  | Switched off, or the client cannot serve it right now.         |
| `POLICY_DENIED`          | 403  | The profile, a setting or a multiplayer server forbids it.     |
| `PAYLOAD_TOO_LARGE`      | 413  | The message or file exceeds the size limit.                    |
| `TIMEOUT`                | 504  | The command did not finish within its deadline.                |
| `QUEUE_FULL`             | 503  | The client task queue is full; nothing was carried out.        |
| `ASSERTION_FAILED`       | 422  | An assertion did not hold; `data` has expected and actual.     |
| `INTERNAL`               | 500  | Unexpected failure, see the client log.                        |

## Contract

`contract.get` describes the API of the running client: every command with its parameters, result
fields and errors, every event, capability and shape. The full document ships in the jar as
`contract/api-v1.json` and next to every release as `-api.json`, so a code generator needs no
running client and no hand-written list. `status.get` lists the capabilities active right now.

What is stable and how to read the contract is described in [Compatibility](Compatibility). Which
commands need a server is described in
[Configuration](Configuration#commands-that-run-on-the-server) and [Multiplayer](Multiplayer).
