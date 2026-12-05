# Compatibility

This page lists the Minecraft versions and loaders the toolkit ships for, and what a tool can count
on across them. Read it before you pin a toolkit build or write a tool against the API.

The toolkit speaks one wire protocol, `api/v1`, on every loader and every Minecraft version. A tool
written against one build keeps working against another as long as the API version in
`GET /api/v1/status` and `GET /api/v1/contract` stays `1`.

## Supported runtimes

| Minecraft | Loader   | Built against | Required          | Java |
|-----------|----------|---------------|-------------------|------|
| 1.20.1    | Fabric   | 0.16.9        | 0.15 or newer     | 17   |
| 1.20.1    | Forge    | 47.3.11       | 47 or newer       | 17   |
| 1.20.1    | NeoForge | -             | -                 | 17   |
| 1.21.1    | Fabric   | 0.16.9        | 0.15 or newer     | 21   |
| 1.21.1    | Forge    | 52.1.20       | 52.1.8 or newer   | 21   |
| 1.21.1    | NeoForge | 21.1.262      | 21.1.0 or newer   | 21   |
| 1.21.11   | Fabric   | 0.18.4        | 0.18 or newer     | 21   |
| 1.21.11   | Forge    | 61.2.4        | 61 or newer       | 21   |
| 1.21.11   | NeoForge | 21.11.48      | 21.11.0 or newer  | 21   |
| 26.1.2    | Fabric   | 0.19.3        | 0.19 or newer     | 25   |
| 26.1.2    | Forge    | 64.1.5        | 64 or newer       | 25   |
| 26.1.2    | NeoForge | 26.1.2.120    | 26.1.2 or newer   | 25   |
| 26.2      | Fabric   | 0.19.5        | 0.19 or newer     | 25   |
| 26.2      | Forge    | 65.1.5        | 65 or newer       | 25   |
| 26.2      | NeoForge | 26.2.0.93     | 26.2 or newer     | 25   |
| 26.3      | Fabric   | 0.19.5        | 0.19 or newer     | 25   |
| 26.3      | Forge    | 66.0.12       | 66 or newer       | 25   |
| 26.3      | NeoForge | 26.3.0.83     | 26.3 or newer     | 25   |

Every Fabric build also needs Fabric API. 1.20.1 has no NeoForge build; use its Forge jar, which is
published as NeoForge compatible.

On the server side, the toolkit mod runs on a server of the same loaders. The Paper plugin is built
for each Minecraft version above against its Paper API and works with every loader build of that
version, see [Multiplayer](Multiplayer).

## Netty and `netty-codec-http`

The WebSocket and HTTP endpoints run on the Netty that Minecraft ships. Up to 1.21.1 the game
brings no HTTP or WebSocket codec, so the toolkit embeds `netty-codec-http`; from 1.21.11 on the
game brings the codec itself.

| Minecraft | Bundled Netty | `netty-codec-http`               |
|-----------|---------------|----------------------------------|
| 1.20.1    | 4.1.82.Final  | embedded by the toolkit, 4.1.82.Final |
| 1.21.1    | 4.1.97.Final  | embedded by the toolkit, 4.1.97.Final |
| 1.21.11   | 4.2.7.Final   | from the game                    |
| 26.1.2    | 4.2.7.Final   | from the game                    |
| 26.2      | 4.2.15.Final  | from the game                    |
| 26.3      | 4.2.16.Final  | from the game                    |

The embedded codec is a jar-in-jar (`META-INF/jars/` on Fabric, `META-INF/jarjar/` on Forge and
NeoForge) in exactly the version of the Netty core the game bundles. No Netty core is embedded, so
the game keeps using its own. A different minor version would load a second Netty core on Forge and
break the game's own networking.

## What a tool may rely on

The endpoints, `session.json` and `shutdown.json` stay as [WebSocket-API](WebSocket-API) describes
them. `contract.get` lists every command, parameter, result field, error code, event and capability
the running client offers, and answers the same document on every loader. Write a tool against the
contract instead of against a loader; [Contract](WebSocket-API#contract) shows where to get it
without a running client.

The contract answers `stability: "stable"`: within `api/v1` a command, field or error code is added
but never renamed, retyped or removed. A single capability can still answer `experimental` for
itself. On 1.20.1 these are `command.run`, `render.profile`, `resource.packs` and `window`.

These fields of the contract tell a tool how to read the rest:

| Field                  | On                  | Meaning                                                   |
|------------------------|---------------------|-----------------------------------------------------------|
| `contributedBy`        | command, capability | `extension:<modId>` when another mod adds the entry through the extension API. The toolkit's own entries leave it out and fall back to `conventions.contributedBy`, which is `core`. |
| `availability`         | command             | Where it runs: `any`, `singleplayer` or `server-granted`. Without it, `conventions.commandAvailability` applies, which is `["any"]`. |
| `optional`, `nullable` | field               | Present only where true. An absent flag is `false`, as `conventions.fieldOptional` and `conventions.fieldNullable` say. |
| `source`               | capability          | Whether the capability runs on the client or the server.  |
| `stateSections`        | contract            | Maps every `include` value of `state.get` to the result keys it writes. `screen` writes `screen`, `window`, `cursor` and `presentation`, so read the mapping instead of hard coding it. |

A capability the client does not offer is missing from `status.get` and from the contract's
capabilities. Asking for it anyway answers `CAPABILITY_UNAVAILABLE`, never a wrong result. Without
an add-on, for example, `recording.providers` lists only `screenshot`.

`state.get` always answers `unavailable`, an array of the requested sections that carry no capture
yet. It is empty when every section answered, never missing.

`input.key` with a `binding` answers `key`, the key the client has bound to it, and
`keySharedWith`, every other binding on that same key. The press reaches all of them, so check the
array instead of assuming the binding you named acted alone.

Responses differ between loaders only in `loader`, `toolkitVersion` and `minecraftVersion`, plus
the fields that are volatile by nature: `sequence`, `capturedAt`, `gameTick`, `pid`, `startedAt`
and every latency. The client tests compare every loader against the same recorded fixture.

## What a tool may not rely on

Port numbers and the session secret are not fixed; read both from `session.json`, see
[WebSocket-API](WebSocket-API#sessionjson). Field order in a JSON answer is not fixed, and numbers
may leave the range an earlier build produced.

`sent` in the answer of `command.run` says the command left the client, never that the server
accepted or executed it. A tool that needs the outcome watches the state or the chat afterwards.

## The test runner in the mod jar

The mod jar carries the test runner in `de.markusbordihn.clientruntimeinterfacetoolkit.testrunner`,
so a mod that wants to test its own client behavior adds the toolkit and writes ordinary JUnit 5
tests:

```groovy
testImplementation group: 'de.markusbordihn.clientruntimeinterfacetoolkit',
    name: 'client_runtime_interface_toolkit-fabric-1.20.1', version: '<version>'
```

Use `-forge-` instead of `-fabric-` for the Forge build, and the Minecraft version of your branch.
JUnit is not part of the publication; a test brings its own. The runner in a shipped jar is inert:
nothing in the mod references it, so it binds no socket and starts no thread unless a test
constructs a `GameClient`. On connect it checks the client's contract and fails with
`IncompatibleClientException` when the client lacks a command the runner was built for. Setup and
use are described in [Getting-Started](Getting-Started) and [Test-Runner](Test-Runner).
