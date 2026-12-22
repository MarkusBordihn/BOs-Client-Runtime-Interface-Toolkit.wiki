# Helpers and Waits

A test acts in the game and checks the result through methods of `GameClient`: commands, input,
inventory, widgets and waits. A `GameClientExtension` such as `CLIENT` in
[Getting Started](Getting-Started) offers all of them. Every wait uses the wait timeout of the
session unless the helper takes a `Duration`.

## Commands

`runCommand(command, Until...)` sends a chat command and waits for the given effects. Without
effects it waits `withCommandSettleTicks` ticks (5 by default, 0 skips the wait).
`runCommandSilently(command, Until...)` (`control.command.run`) runs the command on the server
without chat feedback and answers with its `result` and `feedback`. A command that fails while it
runs answers `result` 0 with the error in `feedback`.

Both run only commands a mod released to the toolkit or `withAllowedCommands` names, see
[Configuration](Configuration#game-commands). A refusal names the call to add, such as
`withAllowedCommands("weather")`.

## Keys and mouse

| Method                                          | What it does                                                    |
|-------------------------------------------------|-----------------------------------------------------------------|
| `pressKey(key)`, `pressBinding(binding)`        | Taps a key or a key binding such as `key.inventory`.            |
| `holdKey`, `holdBinding`                        | Presses and returns a `GameClient.HeldInput` to release it.     |
| `pressBindingAndAwaitScreen(binding, Until...)` | Presses a binding, waits for another screen and the conditions. |
| `attack()`, `useHeldItem()`                     | Clicks the left or right button on what the crosshair hits.     |
| `holdAttack(holdTicks)`, `holdUse(holdTicks)`   | Holds that button for up to 600 ticks, returns a `HeldInput`.   |
| `mineBlock(x, y, z, holdTicks)`                 | Aims at a block and holds the attack button until it is air.    |

In a world without an open screen, keys and bindings go through the game's own key handler, as a
real key press does, so mod key handlers that listen to Forge's `InputEvent.Key` react as well.

A `HeldInput` releases its key or button on `close()`, for the attack and use button also before
`holdTicks` ran out. `mineBlock` returns the ticks the mining took. A block mined right after
another one takes up to 5 ticks longer, as in vanilla.

```java
try (GameClient.HeldInput sneak = CLIENT.holdBinding("key.sneak")) {
  long ticks = CLIENT.mineBlock(2, 64, 0, 200);
  assertTrue(ticks < 40);
}
```

## Looking and using

| Method                               | What it does                                                    |
|--------------------------------------|-----------------------------------------------------------------|
| `lookAt(x, y, z)`                    | Turns to a block's center, waits until the crosshair hits it.   |
| `lookAt(x, y, z, BlockFace)`         | The same, aiming at one side of the block.                      |
| `lookAtPoint(x, y, z)`               | Turns towards any point without waiting.                        |
| `useOnBlock(x, y, z)`                | Aims at a block and uses the held item on it.                   |
| `useOnBlock(x, y, z, BlockFace)`     | The same on one side of the block.                              |
| `openBlockScreen(x, y, z, Until...)` | The same, then waits for another screen and the conditions.     |
| `lookAtEntity(uuid)`                 | Aims at the middle of the entity.                               |
| `attackEntity(uuid)`                 | Aims the same way and attacks.                                  |
| `teleport(x, y, z)`                  | Moves the player and waits until it arrived.                    |

`lookAtEntity` fails when something else ends up under the crosshair. `lookAt` and `useOnBlock`
throw an `IllegalStateException` naming the block under the crosshair when another block hides the
target, after about 1.5 s. A face aims at the center of that side of the full block, so thin shapes
such as fences may be missed. An overload of `teleport` with `yaw` and `pitch` also turns the
camera.

### Walking

| Method                                 | What it does                                               |
|----------------------------------------|------------------------------------------------------------|
| `walkTo(x, y, z)`, `walkTo(Position)`  | Walks in a straight line to the point.                     |
| `walkAlong(List<Position>)`            | Walks to each point in turn.                               |

Both take `WalkOptions` (`withSprint`, `withSneak`, `withJump`, `withRadius`, `withTimeout`) and
answer once the last point is reached, with every key released. The walk plans no way around an
obstacle: it jumps up one block, steps sideways past a corner that blocks one side of the player
and swims at the surface of water. A player that comes no closer for a second ends the walk with a
`CommandFailedException` naming the point and the block in front. A point counts as reached within
`radius` blocks (0.5 by default), so the player rarely stands on it exactly.

```java
CLIENT.walkAlong(List.of(new Position(5.5, 64, 0.5), new Position(5.5, 64, 5.5)));
CLIENT.walkTo(new Position(8.5, 64, 2.5), WalkOptions.DEFAULT.withSprint(true));
```

## Player, inventory and world

| Method                                             | What it does                                    |
|----------------------------------------------------|-------------------------------------------------|
| `playerPosition()`, `playerHealth()`, `gameMode()` | Read the client state.                          |
| `giveItem(item)`, `giveItem(item, count)`          | Gives items, returns the slot that grew.        |
| `setItemInSlot(slot, item, count)`                 | Replaces one slot.                              |
| `equip(item)`                                      | Selects a hotbar slot holding the item.         |
| `inventory()`, `itemCount(item)`                   | Read the inventory or count an item.            |
| `itemStacks(item)`, `slotOf(item)`                 | Find the stacks or the slot holding an item.    |
| `clearInventory()`                                 | Empties it, waits until the client shows that.  |
| `quickMoveSlot(index)`                             | Shift-clicks one slot of the open screen.       |
| `takeItem(item)`                                   | Moves that item out of the open container.      |
| `respawn()`                                        | Brings a dead player back, else does nothing.   |
| `canBreak(x, y, z)`                                | Asks the server if the player may break it.     |
| `assertUnbreakable(x, y, z)`, `assertBreakable(…)` | Fail when the server answers otherwise.         |

`takeItem` returns how many it took and throws an `IllegalStateException` when the container holds
none. Between tests and in `ensureWorld` the runner respawns a dead player on its own.

`canBreak` answers within about a tick and breaks nothing, so a protected block no longer needs a
held attack and a fixed pause. It returns the block, `breakable` and, when it is false, a `reason`:
`no_block`, `unbreakable_block`, `game_mode`, `operator_block`, `spawn_protection`,
`outside_world_border` or `refused_by_server`. The last one is a mod or plugin that refuses the
loader's block break event, as a protected zone does. The server fires that event as for a real
break, so a listener that acts on it acts on the check too. Reach and the held tool are not checked.
The check needs the singleplayer host or a server that grants cooperation; a Paper server refuses it.

`giveItem` puts the items into the inventory without a command (`control.inventory.give`).
`equip` selects the slot with `control.hotbar.select` and gives the item first if the hotbar has
none. `giveItem` and `setItemInSlot` take NBT in braces as in `/give`, such as
`minecraft:stick{display:{Name:'"Wand"'}}`.

Inventory and GUI slots report an item's `nbt()` as the client knows it. Numeric types are lost, so
a byte flag reads 1. The hotbar leaves it out.

`setGameMode`, `setGameRule`, `setGameRules`, `setDayTime` and `setWeather` change the world
without a command and return a `GameClient.TemporaryChange` whose `close()` restores the previous
value. `setDayTime` takes absolute ticks as `/time set` does, so 24000 and more also set the day
count. `addScoreboardObjective`, `showScoreboard`, `setScore`, `addTeam` and `joinTeam` return a
`TemporaryChange` that undoes them.

### Test fixtures

| Method                                | What it does                                    |
|---------------------------------------|-------------------------------------------------|
| `setBlock(x, y, z, block)`            | Places a block.                                 |
| `fill(TestArea, block)`               | Fills an area with a block.                     |
| `spawnEntity(type, x, y, z)`          | Spawns an entity and returns its UUID.          |
| `removeEntity(uuid)`                  | Removes one entity.                             |
| `placeStructure(id or file, x, y, z)` | Places a structure, returns the `TestArea`.     |
| `saveStructure(area, file)`           | Writes an area to a structure file.             |
| `cleanUpFixtures()`                   | Removes spawned entities and clears the areas.  |

`spawnEntity` has overloads with `noAi` and with an `EntitySpawn`, which adds `withRotation`,
`withNbt` and `withNoAi`. `placeStructure` reads a resource id or a `.nbt` file, and an overload
takes a rotation and a mirror. Structure files need a local singleplayer world.

After each test the runner removes the entities it spawned and fills every touched area with air,
as `cleanUpFixtures()` does at any time.

```java
UUID zombie = CLIENT.spawnEntity("minecraft:zombie", 2.5, 64, 0.5, true);
CLIENT.runCommand(
    "kill " + zombie, Until.entityAbsent(Parameters.of("uuid", zombie.toString())));
```

### Game files and log

`gameDirectory()` and `configDirectory()` locate the client's files. `overrideFile(path, content)`
writes a file and returns a `FileOverride` whose `close()` puts the old content back or deletes the
file. To check the log, `gameLog().mark()` remembers the end of `logs/latest.log`, and
`awaitLogLine(mark, pattern)` waits for a matching line written after it.

## Finding widgets

A `By` locator names a widget or slot of the open screen. The helpers that click, hover or wait
for a widget all take one.

| Locator                                     | Matches                                    |
|---------------------------------------------|--------------------------------------------|
| `By.id(id)`                                 | the id from `state.gui.get`                |
| `By.text(text)`, `By.text(text, index)`     | the visible text                           |
| `By.translationKey(key)`, with index        | the translation key of the text            |
| `By.role(role)`, `By.role(role, index)`     | a widget role, see below                   |
| `By.slot(slot)`                             | a container slot                           |
| `By.position(x, y)`                         | the widget under a GUI-scaled point        |
| `By.tooltip(text)`, with index              | the tooltip text                           |
| `By.tooltipTranslationKey(key)`, with index | the translation key of the tooltip         |
| `By.className(name)`                        | the exact widget class name                |
| `By.fromPackage(package)`                   | any widget class in that package or below  |

Roles are `button`, `checkbox`, `slider`, `editbox`, `list`, `listentry`, `tab`, `cycle`, `image`,
`container`, `region` and `unknown`, as `state.gui.get` reports them.

### Regions a mod draws itself

Cells, doors or tabs that a screen draws itself are no widgets, so `state.gui.get` cannot see them.
A mod makes them addressable by registering regions for its screen class on the client:

```java
GuiRegions.INSTANCE.register(RewardScreen.class, screen -> List.of(
    GuiRegions.withText(
        GuiRegion.of("daily_rewards:day_3", screen.dayLeft(3), screen.dayTop(3), 24, 24),
        Component.translatable("daily_rewards.day", 3))
        .withValue(screen.isClaimed(3) ? "claimed" : "open")
        .withEnabled(screen.isClaimable(3))));
```

The provider runs on every screen inspection, so the bounds follow the layout. They are GUI-scaled
screen coordinates. A region is listed after the widgets with its id, role `region` (or the one set
with `withRole`), text, tooltip, value and enabled state, and works with every locator above,
`Until.widgetPresent` and `Until.widgetEnabled` included. A click reaches the screen at the centre
of the region, the way a player's click does. Ids are a mod id and a path such as
`daily_rewards:day_3`; a second region with a taken id is skipped and logged once. Register from
client-only code that runs only when the toolkit is loaded, so the mod still starts without it.

`locator.and(other)` needs both to match, and `withIndex(n)` on any locator picks the n-th match,
counted from 0.

The client itself understands `id`, `text`, `translationKey` and `role` (each of the last three
with an optional index), `slot` and `position`. Only these work in `Until.widgetPresent`,
`Until.widgetEnabled` (not `slot`) and a raw `target`. The runner resolves the others itself, so
they work with `click`, `hover`, `type`, `widget`, `findWidget` and `findWidgets`.

`click`, `hover` and `type` wait for the widget and fail when several widgets match a locator
without an index. They name the screen the widget was found on, so the input is refused if another
screen opened in between. A widget that is not found lists the widgets the screen offered instead.

| Method                              | What it does                                |
|-------------------------------------|---------------------------------------------|
| `widget(By)`                        | Waits for a widget and returns it.          |
| `findWidget(By)`, `findWidgets(By)` | Look up widgets without waiting.            |
| `awaitWidget(By, Predicate)`        | Waits until the widget meets the predicate. |
| `isEnabled(By)`, `isVisible(By)`    | Read a widget.                              |
| `menuSlots()`, `menuSlot(index)`    | Read the container slots.                   |

## Screen helpers

| Method                                        | What it does                                    |
|-----------------------------------------------|-------------------------------------------------|
| `clickAndAwait(By, Until...)`                 | Clicks and waits for the given effects.         |
| `clickAndAwaitScreen(By)`                     | Clicks and waits for another open screen.       |
| `closeScreen()`                               | Closes the open screen.                         |
| `closeAllScreens()`                           | Closes stacked screens one by one.              |
| `screenId()`, `isScreenInstanceOf(className)` | Read the open screen.                           |

`clickAndAwait` also works for effects on the same screen and needs at least one condition. To
close a screen with a click, use `click` and then `await(Until.noScreen())`.

```java
CLIENT.clickAndAwait(By.role("checkbox", 1), Until.widgetEnabled(By.id("apply")));
CLIENT.clickAndAwaitScreen(By.translationKey("gui.done"));
```

To check where on the screen something changed, compare frames, see
[Screenshots and Layout Checks](Screenshots-and-Layout-Checks#screen-changes).

## Waits and assertions

A wait blocks until its conditions hold or its timeout ends; an assertion checks once. Both take
the `Until` conditions listed below.

| Method                                         | What it does                                            |
|------------------------------------------------|---------------------------------------------------------|
| `await(Until...)`                              | Waits until all conditions hold.                        |
| `awaitAny(Until...)`                           | Waits until one condition holds.                        |
| `awaitFirst(Until...)`                         | The same, returns the condition that held.              |
| `tryAwait(Until...)`                           | Like `await`, but answers `false` instead of throwing.  |
| `assertState(Until...)`, `assertAnyState`      | Check once, throw with expected and actual values.      |
| `checkState(Until...)`, `checkAnyState`        | Check once and answer the outcome without throwing.     |
| `assertNever(Duration, Until...)`              | Fails when one condition holds within that time.        |
| `awaitValue(expectation, Supplier, Predicate)` | Polls a value of your own until it meets the predicate. |
| `awaitEntity(query, Predicate)`                | Waits for a matching entity and returns it.             |

A timed-out wait lists, per condition, whether it held and the actual value, plus the open screen.
A `checkState` that does not hold never becomes the failure in a run's evidence. Waits do not end
when the player dies; `awaitFirst` with `Until.screen("minecraft:death")` catches that.

### Screen conditions

| Condition                                            | Holds when                                       |
|------------------------------------------------------|--------------------------------------------------|
| `Until.screen(id)`, `Until.screenNot(id)`            | The open screen has that id, or another one.     |
| `Until.noScreen()`                                   | No screen is open.                               |
| `Until.screenInstanceOf(className)`                  | The screen is of that class or a subclass.       |
| `Until.widgetPresent(By)`, `Until.widgetEnabled(By)` | The widget is there, or there and enabled.       |
| `Until.layoutClean()`                                | The widgets show no layout issue.                |

`screenInstanceOf` takes class names as `classHierarchy` of `state.screen.get` reports them. Which
locators the client can resolve for `widgetPresent` and `widgetEnabled` is listed under
[Finding widgets](#finding-widgets), and the layout checks under
[Screenshots and Layout Checks](Screenshots-and-Layout-Checks#layout-checks).

### World and player conditions

| Condition                                                | Checks                                    |
|----------------------------------------------------------|-------------------------------------------|
| `Until.worldLoaded(boolean)`, `playerAvailable(boolean)` | Whether a world and a player are there.   |
| `Until.resourcesLoaded()`                                | That resource loading has finished.       |
| `Until.chunksRendered()`                                 | That the chunks in view are shown.        |
| `Until.positionWithin(x, y, z, radius)`, `dimension(id)` | Where the player is.                      |
| `Until.movedBeyond(distance)`                            | How far the player moved.                 |
| `Until.rotationWithin(yaw, pitch)`, with `tolerance`     | Where the player looks.                   |
| `Until.healthAtLeast`, `playerOnFire`                    | Health and fire of the own player.        |
| `Until.onGround()`, `airAtLeast(airTicks)`               | Footing and breath of the own player.     |
| `Until.playerEffect`, `playerEffectAbsent`               | Effects of the own player.                |
| `Until.playerShoulder`, `playerShoulderEmpty`            | What sits on the own player's shoulders.  |
| `Until.hotbarSlot(slot)`                                 | The selected hotbar slot.                 |
| `Until.itemInSlot(slot, item)`, with `count`             | The item in a slot.                       |
| `Until.itemCount(item, atLeast)`                         | How many of an item the inventory holds.  |
| `Until.blockState(x, y, z, block)`                       | A block, optionally its state properties. |
| `Until.targetBlock(block)`, `targetBlockAt(x, y, z)`     | The block under the crosshair.            |
| `Until.targetKind(kind)`                                 | What the crosshair hits.                  |
| `Until.destroyStageAtLeast(stage)`                       | The crack stage of a mined block, 0 to 9. |
| `Until.dayTimeWithin(from, to)`                          | The day time, in ticks from 0 to 23999.   |
| `Until.entityPresent(query)`, `entityAbsent(query)`      | Entities as `state.entities.get` reads.   |
| `Until.not(condition)`                                   | That the condition does not hold.         |

`chunksRendered` holds once no chunk in view waits to be built and the section of the player is
fully shown. `movedBeyond` holds once the player is more than `distance` blocks away from the
position at the request. `rotationWithin` holds while the look direction is within the tolerance
(1 degree by default), also across the yaw seam. `airAtLeast` counts air in ticks, 300 is a full
breath. The player state also reports `air`, `maxAir`, `inWater` and `onClimbable`. Its `moving`
stays true for a survival player standing on the ground, so wait with `Until.playerStill` instead.

Inventory slot -1 is the carried stack, 0 to 8 the hotbar and 9 to 40 the rest. `blockState` and
`targetBlockAt` also take a `BlockPosition`. `targetKind` takes `block`, `entity` or `miss`.
`dayTimeWithin` may wrap around midnight. In an entity query, `type` or `uuid` narrow the match
and `radius` (1 to 32, default 16) sets the range around the player. `Until.not` also holds while
the value of its condition is unknown.

The target's `destroyStage` reads the crack stage and is missing while no block is being mined, so
an aborted mining can be measured. `mouseGrabbed` stays false while the toolkit drives the client,
also during mining.

### Conditions that only work in a wait

These conditions depend on time passing, so they only work in a wait. `assertState`,
`checkState` and `Until.not` reject them.

| Condition                            | Holds when                                                  |
|--------------------------------------|-------------------------------------------------------------|
| `Until.ticksElapsed(ticks)`          | That many ticks have passed.                                |
| `Until.chatMessage(text)`            | A chat or action bar line contains the text.                |
| `Until.chatMessageMatching(pattern)` | Such a line matches the regular expression.                 |
| `Until.eventReceived(name)`          | An event, event family or event of your mod arrived.        |
| `Until.settled(ticks)`               | The screen has not changed for that many ticks.             |
| `Until.playerStill(ticks)`           | The player has not moved for that many ticks.               |

`ticksElapsed`, `movedBeyond`, the chat conditions and `eventReceived` count from the request.
`settled` counts from the last screen change, so a screen that has been still for long enough holds
at once; it also waits until no injected action is still queued. `playerStill` counts from the
request or the last move of the player, whichever came later.

Chat conditions only see messages arriving after the wait started. On the wire `overlay: true`
matches only the action bar, `false` only the chat. The `lifecycle.resources.reloaded` event fires
when the resource loading overlay closes.

`awaitExtensionEvent(name, trigger)` subscribes to `extension.event`, runs the trigger and returns
the first event your mod publishes under `name`, so a mod can report its own readiness. It ends any
`extension.event` subscription of the test.

## A clean scene

Worlds the runner creates already turn command feedback off, see
[Test Runner](Test-Runner#the-test-world). Elsewhere `setGameRule("sendCommandFeedback", false)`
does it until its `TemporaryChange` closes. The game rule only silences success messages; a failure
such as "No entity was found" still reaches the chat.

`resetScene()` (`control.world.reset`) clears a scene in one request. Within 64 blocks it removes
every entity except players and every dropped item, then clears inventory, effects and fire and
fills up health and food. The helper returns once the client shows the result.

`resetScene(SceneReset)` picks the parts with `withRadius` (at most 128), `withEntities`,
`withEntityTypes`, `withKeepTags`, `withItems`, `withInventory`, `withEffects`, `withFire`,
`withHealth`, `withFood` and `withExperience`. Experience stays unless the `SceneReset` asks for
it, and entities with one of the `keepTags` stay as well.

`clearEntities(type, radius)` (`control.entity.clear`) removes one entity type within at most 128
blocks and returns how many it removed. `clearChat()` (`chat.clear`) empties the chat, so showing
it again shows none of the earlier messages. `withChat(show, clearHistory)` shows or hides the
chat for one scene and restores it on close.

```java
CLIENT.resetScene(SceneReset.DEFAULT.withRadius(32).withKeepTags("scene_prop"));
try (GameClient.TemporaryChange chat = CLIENT.withChat(true, true)) {
  CLIENT.runCommand("say ready", Until.chatMessage("ready"));
  CLIENT.saveScreenshot("chat");
}
```

Next: [Screenshots and Layout Checks](Screenshots-and-Layout-Checks).
