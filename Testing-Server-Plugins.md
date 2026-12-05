# Testing server plugins

This page is for developers of Paper plugins who want to check their plugin with a real Minecraft
client: open its menus, click through them, run its commands and look at the result, from an
automated test instead of by hand.

The toolkit was written for testing client mods, and that is what it is mostly used for. Plugin
testing works and is covered by the toolkit's own tests against a real Paper server, but it has seen
little use outside of them so far. If something does not fit your plugin, please open an
[issue](https://github.com/MarkusBordihn/BOs-Client-Runtime-Interface-Toolkit/issues).

## What you need

| Where      | What                                                                                |
|------------|-------------------------------------------------------------------------------------|
| Client     | A Fabric, Forge or NeoForge client of your Minecraft version with the toolkit mod.   |
| Server     | Your Paper test server with your plugin, and a way for the server to consent.        |
| Your tests | JUnit with the toolkit's test runner, or any language that speaks WebSockets.        |

The server has to agree before the toolkit acts on it. Without that, the client only reads what the
player sees, so nobody can turn the toolkit into a bot or a cheat client for a server that did not
ask for it. For a test server there are two easy ways:

1. Run the test server on your own machine in offline mode (`online-mode=false`) and connect
   through `localhost`. Nothing has to be installed on the server for that.
2. Install the toolkit's [Paper plugin](Multiplayer#the-paper-plugin) next to your plugin and list
   the test account in its `config.yml`. This also works for a test server on another machine.

All ways and what each of them allows are listed in [Multiplayer](Multiplayer#how-a-server-consents).

## Driving the client

Start the client in your launcher as usual. The toolkit writes the port and secret of its API to
`config/client_runtime_interface_toolkit/session.json` in the game directory. A JUnit test attaches
to that client, joins the server and works with it:

```java
class ShopPluginClientTest {

  private static final String CHEST_MENU =
      "net.minecraft.client.gui.screens.inventory.ContainerScreen";

  @RegisterExtension
  static final GameClientExtension CLIENT =
      GameClientExtension.of(GameClient.attach().withGameDirectory(Path.of("<game directory>")));

  @Test
  void shopMenuOpens() {
    CLIENT.joinServer("localhost:25565");
    CLIENT.runCommand("shop", Until.screenInstanceOf(CHEST_MENU));
    CLIENT.saveScreenshot("shop-menu");
  }
}
```

The test runner is part of the toolkit mod jar, see
[Getting Started](Getting-Started#without-the-plugin) for the test dependencies. A tool in another
language connects to the same API, see [WebSocket API](WebSocket-API).

The toolkit only runs game commands it was told about. Put the commands of your plugin into
`command_allowlist` of the client's `config/client_runtime_interface_toolkit/toolkit.properties`,
for example `command_allowlist=shop`, see [Configuration](Configuration#game-commands).

## What works on a plugin server

With the server's consent a test can press keys, move and look around, click in menus and
inventories, run commands and read the screen, its widgets, the inventory, blocks and entities near
the player. A plugin menu built from an inventory opens on the client as an ordinary chest screen,
so the [inventory and widget helpers](Helpers-and-Waits) work on it.

Typing into chat, signs, books and command blocks stays refused on every multiplayer server. The
commands that prepare a test scene on the server, such as `control.player.teleport`,
`control.inventory.give` or `control.world.time`, need the toolkit mod on a Fabric, Forge or
NeoForge server and are not available on Paper. Use your own commands or the server console for the scene instead.
