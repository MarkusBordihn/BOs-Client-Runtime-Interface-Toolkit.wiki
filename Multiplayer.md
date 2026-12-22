# Multiplayer servers

The toolkit can drive a client on a multiplayer server, for example to test a server plugin with a
real client: join, open its menus, click, move and read the results. It does this only where the
server agrees. A client with the toolkit installed cannot be turned into a bot for any server by
changing its own configuration. [Testing server plugins](Testing-Server-Plugins) walks through the
setup for plugin developers.

## What works without the server's consent

On every server the toolkit reads what the player sees and knows about themselves: `status.get`,
the screen and its widgets, screenshots, the events of the own player and its client-side state,
such as position, health and inventory.

Everything that acts or looks beyond the own player is refused with `POLICY_DENIED`, whose message
names the ways to consent, or with `CAPABILITY_UNAVAILABLE`. That covers input, camera moves, menu
clicks, `command.run`, `world.leave`, `client.quit` and resource pack changes, as well as
`state.block`, `state.entities` and every wait or assertion that reads them. `state.server.player.get` and
the `control.*` commands need a grant from the server, see
[Configuration](Configuration#commands-that-run-on-the-server).

Typing into chat, signs, books and command blocks stays refused on every multiplayer server,
consent or not.

## How a server consents

A server consents in one of four ways. `status.get` reports in `multiplayerConsent` which one
applies, or `none`:

| Way                                                             | `multiplayerConsent` | Capabilities                                    |
|-----------------------------------------------------------------|----------------------|-------------------------------------------------|
| [A server on the same machine](#a-server-on-the-same-machine)   | `loopback_server`    | `coop.control`, `state.block`, `state.entities` |
| [The MOTD marker](#the-motd-marker)                             | `server_marker`      | `coop.control`, `state.block`, `state.entities` |
| [The Paper plugin](#the-paper-plugin)                           | `server_grant`       | `coop.control`, `state.block`, `state.entities`, `state.server.player` |
| [The toolkit mod on the server](#the-toolkit-mod-on-the-server) | `server_grant`       | `coop.control`, `state.block`, `state.entities`, `state.server.player`, and `world.setup` with `cooperation_world_setup=true` |

The `cooperation` object of `status.get` shows a server grant with its capabilities, and the event
`cooperation.grant.changed` reports every change. What each capability unlocks is listed under
[Payload](#payload).

### A server on the same machine

A server in offline mode (`online-mode=false`) that the client reaches over a loopback address
(`localhost`, `127.0.0.1` to `127.255.255.255`, `::1`) is allowed without anything on the server.
This covers local development and test servers, dedicated or not. The toolkit checks the address
the connection actually uses, not the name typed in, so connect through `localhost`; the LAN
address of the same machine counts as another machine.

A local server in online mode needs the MOTD marker or a grant. Its connection is encrypted, and
so is a local relay that forwards `localhost` to a foreign online server; the toolkit cannot tell
the two apart.

Set `allow_multiplayer_control=false` in the client's `toolkit.properties` to refuse this as well.

### The MOTD marker

A server whose MOTD contains `[client_runtime_interface_toolkit:allow]` allows every toolkit
client. `[client_runtime_interface_toolkit:allow=Steve,Alex]` allows only the listed player names,
ignoring case. The toolkit reads the MOTD the server reports to the joined client, with colors and
formatting removed. The marker works even with `allow_multiplayer_control=false`.

The marker is the quickest way for a server that runs no plugin, but every player sees it in the
server list, and in offline mode (`online-mode=false`) anyone can join under a listed name.

### The Paper plugin

The Paper plugin grants listed players control (`coop.control`), `state.block`, `state.entities`
and the server-side player state that `state.server.player.get` reads. The `control.*` commands
stay refused; they need the toolkit mod on a Fabric, Forge or NeoForge server.

1. Put the plugin jar (`client_runtime_interface_toolkit-paper-1.20.1-<version>.jar`) into the
   server's `plugins/` folder and start the server once.
2. Edit `plugins/ClientRuntimeInterfaceToolkit/config.yml`:

   ```yaml
   cooperation_enabled: true
   cooperation_allowed_players:
     - Steve
     - 069a79f4-44e9-4726-a5be-fca90e38aaf5
   cooperation_allow_offline_mode: false
   ```

3. Restart the server. A listed player is granted control right after joining.

`cooperation_enabled` is `false` by default, and the list is empty. An entry is a player name,
ignoring case, or a UUID.

`/client_runtime_interface_toolkit revoke <player>` takes a grant back until the player joins
again. It needs the permission `clientruntimeinterfacetoolkit.revoke`, which operators have.
Disabling the plugin revokes every grant.

Listed players are refused on a server in offline mode unless `cooperation_allow_offline_mode` is
`true`. Set it only on a test server nobody else can reach, or behind a proxy such as Velocity that
checks the accounts itself, because the backend server of a proxy runs in offline mode.

The plugin works with every loader build of the toolkit. It is built per Minecraft version against
that version's Paper API; Spigot is not tested.

### The toolkit mod on the server

A Fabric, Forge or NeoForge server with the toolkit mod grants players through its
`config/client_runtime_interface_toolkit/cooperation.properties`:

| Key                              | Default | Meaning                                                  |
|----------------------------------|---------|----------------------------------------------------------|
| `cooperation_enabled`            | `false` | Offers the cooperation channel to joining players.       |
| `cooperation_allowed_players`    | empty   | Comma separated player names or UUIDs. An empty list grants nobody anything. |
| `cooperation_world_setup`        | `false` | Also grants the `control.*` commands. No effect while `cooperation_enabled` is `false`. |
| `cooperation_allow_offline_mode` | `false` | Allows listed players although `online-mode` is `false`, where a name or UUID proves nothing. |

A listed player is granted `coop.control`, `state.block`, `state.entities` and
`state.server.player`, plus `world.setup` with `cooperation_world_setup=true`. The host of a
singleplayer or opened world is always granted everything.

### The client side

`server_cooperation=reject` in the client's `toolkit.properties` refuses every server grant, and
the client then sends no hello to any server. The loopback rule and the MOTD marker still allow
input, menus and `command.run`, but `state.block`, `state.entities`, `state.server.player.get` and
the `control.*` commands are gone, in singleplayer as well.

## The cooperation protocol

The Paper plugin and the toolkit mod speak the same small protocol, so any server software, proxy
or plugin can grant the toolkit without either of them. Nothing in it is secret; the
[Limits](#limits) explain why hiding it would not help.

### Flow

1. The client joins and sends a `hello` on the channel `client_runtime_interface_toolkit:coop`.
   The hello carries no name: the server already knows which player sent it, and in online mode
   that player is authenticated.
2. The server decides by its own rules and answers with a `grant`. A grant without capabilities
   grants nothing.
3. The client sends its server-side requests with the grant id; the server answers each one.
4. The server may send a `revocation` at any time. Leaving the server ends the grant as well.

Send nothing before the client has registered the channel (`minecraft:register`). Bukkit drops a
plugin message on a channel the player has not registered.

### Framing

Every loader build of the toolkit wraps the payload like `FriendlyByteBuf.writeByteArray`: a
VarInt length, then the payload. Nothing comes before it.

### Payload

Big-endian, as Java's `DataOutputStream` writes it, at most 30720 bytes. A string is an unsigned
16-bit byte length and UTF-8 bytes, at most 256 bytes in the messages below. A list is an unsigned
byte count, at most 16, followed by its strings. The first byte names the message:

| Byte | Message      | Direction        | Fields                                                  |
|------|--------------|------------------|---------------------------------------------------------|
| `0`  | `hello`      | client to server | `int` protocol, currently `7`                           |
| `1`  | `grant`      | server to client | `int` protocol, list of capability ids, string grant id |
| `2`  | `revocation` | server to client | string grant id, string reason                          |
| `3`  | `request`    | client to server | string grant id, `int` request id, byte type, fields    |
| `4`  | `response`   | server to client | `int` request id, byte type, fields                     |

The server grants nothing to a hello with another protocol version. The client treats a grant
without capabilities or with another protocol as no grant and drops an active one. It ignores a
revocation whose grant id is not the active one.

| Capability id         | Grants                                                         |
|-----------------------|----------------------------------------------------------------|
| `coop.control`        | consent: input, camera, menus and the commands listed above    |
| `state.block`         | `state.block` and the waits and assertions reading it          |
| `state.entities`      | `state.entities` and the waits and assertions reading it       |
| `state.server.player` | `state.server.player.get` and `.canBreak`, answered by the server |
| `world.setup`         | the `control.*` commands, answered by the server               |

A response of type `0` is a refusal: string error code (such as `CAPABILITY_UNAVAILABLE`), string
message. A server that only grants consent answers every request with a refusal, or the client
waits 5 seconds for each one. The toolkit's own servers refuse more than 10 requests per second
and player with `RATE_LIMITED`, see [Request limits](Configuration#request-limits). The other
request and response types are defined in `CoopPayloadCodec` of the core.

A `hello` on the wire is `05 00 00 00 00 07`: the VarInt length 5, the message byte `0` and the
protocol `7`.

## Joining a server from a test

`world.join` connects the way Direct Connect does. It needs a client with no world loaded.
`GameClient.joinServer` leaves a loaded world first and waits until the player is in the world:

```java
client.joinServer("localhost:25565");
```

`ensureWorld` refuses on a multiplayer server; `onMultiplayerServer()` tells which case applies.

## How the toolkit tests this

`allClientServerTests` in `core/` starts the client of every loader and real Paper servers on
`127.0.0.1`. `clientServerTest` covers a server on this machine, the MOTD marker, a plugin grant
and `/client_runtime_interface_toolkit revoke`. It also logs in alone, checks `list` on the server
and puts items into a chest that the server then holds. `clientServerDeniedTest` starts the client
with `allow_multiplayer_control=false` and checks that a server without consent leaves it only its
own player and the screen.

The build downloads the Paper server named by `paper_server_build` in `core/gradle.properties`
once into the Gradle user home and checks it against `paper_server_sha256`. The test servers run in
offline mode, one directory per loader (`core/Paper/run/server-<loader>`), and accept the
Minecraft EULA there. The tests are part of `allClientTests` and need a desktop session like every
client test.

## Limits

The consent check is a hurdle, not a lock. The protocol has no signature or time-based code,
because the client could only check one with a key it ships itself, and anyone can read that key
from the mod. Each grant gets a new random id, so a request from an earlier grant is refused.

A modified toolkit gets through, and so does a proxy that rewrites the MOTD or answers the
cooperation channel. A relay on this machine to a foreign offline-mode server counts as a server on
this machine, because the connection is not encrypted either; set `allow_multiplayer_control=false`
if that matters to you.

In the other direction, a toolkit client shows itself to every server. When it joins, it asks for a
grant on the channel `client_runtime_interface_toolkit:coop`, so a server or anti-cheat plugin can
recognize and kick it. With `server_cooperation=reject` it sends no hello.
