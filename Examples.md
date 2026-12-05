# Examples

The mods on this page run real client tests with the toolkit's test runner on their `1.20.1`
branches. The links lead straight to the test files on GitHub, so you can see how a test is set up
before you write your own.

Each of these mods also has its own helpers on top of the toolkit. The toolkit covers most of what
a client test needs: starting the client and the world, input, waits, game state, screenshots and
layout checks. It cannot know the mod itself, though: its scenes, commands, item data, saved files
and what a correct picture looks like. That part lives in each mod's `ClientTestBase` or in small
helper classes next to the tests.

Easy NPC and Easy Mob Farm are walked through in detail below; the snippets are trimmed from the
real files. [Other mods](#other-mods) lists more test suites that each show a different technique.

The setup itself is described in [Getting Started](Getting-Started) and [Test Runner](Test-Runner).
The helpers used below are listed in [Helpers and Waits](Helpers-and-Waits) and
[Screenshots and Layout Checks](Screenshots-and-Layout-Checks).

## Easy NPC

Easy NPC has two Gradle builds, `core/` and `config-ui/`. Each one applies the plugin on its own and
has its own client tests under `Common/src/clientTest`.

### Build setup

The root `build.gradle` of each build puts the plugin on the `buildscript` classpath only when it
exists in Maven Local ([core/build.gradle][npc-core-build], [config-ui/build.gradle][npc-ui-build]):

```groovy
buildscript {
  // The toolkit is only published to Maven Local, so its client test plugin stays optional and a
  // machine without it still builds and runs the game tests.
  String toolkitPluginModule = "client_runtime_interface_toolkit-gradle-plugin-${minecraft_version}"
  String toolkitPluginVersion = '2.2.0'
  File toolkitPluginDirectory = new File(
      System.getProperty('maven.repo.local', "${System.getProperty('user.home')}/.m2/repository"),
      "de/markusbordihn/clientruntimeinterfacetoolkit/${toolkitPluginModule}/${toolkitPluginVersion}")
  ext.clientRuntimeTestPluginAvailable = toolkitPluginDirectory.isDirectory()
  repositories {
    mavenLocal {
      content {
        includeGroup 'de.markusbordihn.clientruntimeinterfacetoolkit'
      }
    }
  }
  dependencies {
    if (clientRuntimeTestPluginAvailable) {
      classpath "de.markusbordihn.clientruntimeinterfacetoolkit:${toolkitPluginModule}:${toolkitPluginVersion}"
    }
  }
}
```

The plugin is applied at the end of the same file, behind the same flag. The `mavenLocal` block
only serves the toolkit group, so no other dependency resolves from Maven Local by accident.
`toolkitPluginVersion` has to match the toolkit version in Maven Local; otherwise the guard leaves
the plugin out.

`core/` uses the plugin defaults. `config-ui/` sets the log markers the run scans for errors to the
core mod's name and id. By default the plugin uses `mod_name` and `mod_id` of the build, which are
`Easy NPC Config UI` and `easy_npc_config_ui` there:

```groovy
if (clientRuntimeTestPluginAvailable) {
  apply plugin: 'de.markusbordihn.clientruntimeinterfacetoolkit.client-test'
  clientRuntimeTest {
    errorLogMarkers = ['Easy NPC', 'easy_npc']
  }
}
```

On Forge the build defines the `clientTest` run itself
([Getting Started](Getting-Started#apply-the-plugin)). Easy NPC defines it next to its other runs
([core/Forge/build.gradle][npc-core-forge]):

```groovy
runs {
  client {
    workingDirectory project.file('run/client')
    // ...
  }

  if (rootProject.findProperty('clientRuntimeTest')?.isAvailable()) {
    clientTest {
      parent minecraft.runs.client
      workingDirectory project.file('run/clienttest')
    }
  }
}
```

The guard reads the extension through `findProperty`, so the run only exists when the plugin is
applied and the toolkit jars are in Maven Local. The run gets its own working directory, because
the plugin empties it before each run.

`config-ui/` loads some mods only for client test runs. Development helpers such as JEI and Xaero's
Minimap stay out of every test run, "because they are not needed there and can crash the game test
server" ([config-ui/build.gradle][npc-ui-build], [config-ui/Fabric/build.gradle][npc-ui-fabric]):

```groovy
ext.isTestRun = gradle.startParameter.taskNames.any {
  def taskName = it.toLowerCase()
  return ['gametest', 'clienttest', 'fullcheck'].any { testTask -> taskName.contains(testTask) }
}

ext.isClientTestRun = gradle.startParameter.taskNames.any {
  it.toLowerCase().contains('clienttest')
}
```

```groovy
if (!isTestRun && project.hasProperty('fabric_jei_version') && project.fabric_jei_version) {
  modLocalRuntime("maven.modrinth:jei:${project.fabric_jei_version}")
}

if (isClientTestRun) {
  modRuntimeOnly("maven.modrinth:armourers-workshop:${project.fabric_armourers_workshop_version}")
}
```

### Test structure

Each build has one abstract `ClientTestBase` that all test classes extend
([core ClientTestBase][npc-core-base], [config-ui ClientTestBase][npc-ui-base]). It registers one
shared client for the whole run:

```java
abstract class ClientTestBase {

  @RegisterExtension
  static final GameClientExtension client =
      GameClientExtension.shared(ClientTestBase::configureLaunch);

  private static GameClientBuilder configureLaunch(GameClientBuilder builder) {
    return builder
        .withSuiteName("Easy NPC core")
        .withWindowSize(1280, 720)
        .withGuiScale(2)
        .withAllowedCommands("summon", "kill", "tag", "easy_npc")
        .withWorld()
        .withLayoutChecksOnScreenshot();
  }
}
```

`shared` starts one client and one world for all test classes, so a class does not pay for a
client start. The fixed window size and GUI scale keep screenshots and pixel regions comparable
between runs. `withAllowedCommands` names the commands the tests may run; the config-ui build
allows `easy_npc_config_ui`, `easy_npc` and `armourers` instead. `withLayoutChecksOnScreenshot()`
runs the layout checks with every `saveScreenshot` and writes the findings to `layout-issues.txt`,
without failing the test.

The base classes also hold the scene helpers. Scenes are structure files under
`src/clientTest/resources/structures/`. `placeScene` copies one from the class path to a temporary
file and places it with `client.placeStructure`. The config-ui base adds helpers that spawn a test
NPC on a platform, open its configuration screen by command and open a sub page by its buttons.

Tests that depend on another mod carry `@EnabledIfModLoaded`, for example
`@EnabledIfModLoaded("armourers_workshop")` or `@EnabledIfModLoaded("epicfight")`. They are
skipped on a loader where that mod is not present.

### Example: dialog screen click-through

[DialogScreenClientTest][npc-dialog] summons an NPC with a dialog, opens it by command, and clicks
the button by its resolved text:

```java
@Test
@DisplayName("Dialog button resolves @npc and closes the dialog on click")
void dialogButtonResolvesNpcNameAndCloses() {
  client.runCommand(
      "summon easy_npc:humanoid ~ ~ ~3 {Tags:[\"" + TEST_TAG + "\"],CustomName:'\"Tester\"',"
          + "DialogData:{...Buttons:[{Name:\"Talk to @npc\",Label:\"talk\","
          + "Actions:[{Type:\"CLOSE_DIALOG\"}]}]}]}}");
  client.runCommand(
      "easy_npc dialog open " + TEST_NPC_SELECTOR + " @s",
      Until.screen(DIALOG_SCREEN_ID),
      Until.widgetPresent(By.text("Talk to Tester")));

  client.saveScreenshot("dialog");
  client.click(By.text("Talk to Tester"), Until.NO_SCREEN_ID);
}

@AfterEach
void removeTestNpc() {
  client.runCommand("kill @e[tag=" + TEST_TAG + "]");
  client.clearInventory();
}
```

`By.text("Talk to Tester")` only matches when `@npc` was replaced by the NPC name, and the click
only passes when the button action closes the screen. The same class checks that the Bank Teller
preset locks the withdraw button but not the deposit button with the same label. It uses
`addScoreboardObjective` in a try-with-resources block, so the objective is removed again.

### Example: entity rendering by frame comparison

[SkinTypeRenderClientTest][npc-skin] checks how skin types render without reference images. It
keeps a frame of the empty platform, spawns an NPC with the default skin to find its screen bounds,
and compares the tested skin against that frame:

```java
@ParameterizedTest(name = "{0}")
@CsvSource(delimiter = '|', value = {
    "custom_skin_without_uuid | SkinData:{Type:\"CUSTOM\"}",
    "custom_skin_with_short_uuid | SkinData:{Type:\"CUSTOM\",UUID:[I;1,2]}",
    // ...
})
@DisplayName("Skins without a usable UUID spawn and render the default skin")
void skinsWithoutUsableUUIDRenderDefaultSkin(String caseName, String skinData) {
  String emptyPlatformFrame = retainEmptyPlatformFrame();
  UUID defaultSkinNPCUUID = spawnWithoutNameFacingPlayer(DEFAULT_SKIN_DATA);
  CaptureCrop npcBounds = changedBounds(emptyPlatformFrame);
  String defaultSkinFrame = client.retainFrame();
  removeAndAwaitAbsent(defaultSkinNPCUUID);

  UUID testedNPCUUID = spawnWithoutNameFacingPlayer(skinData);
  client.await(Until.ticksElapsed(SKIN_RENDER_TICKS));
  double skinChange = regionChange(defaultSkinFrame, npcBounds, npcBounds.height());
  client.saveScreenshot(caseName);
  removeAndAwaitAbsent(testedNPCUUID);

  assertTrue(
      skinChange <= MAXIMUM_DEFAULT_SKIN_CHANGED_RATIO,
      caseName + " differs from the default skin in " + skinChange + " of the NPC area");
}
```

Broken skin data must not crash the client and must fall back to the default skin. The NPC bounds
come from the frame itself, so the test does not depend on exact pixel positions. Other tests in
the class write a server skin with `client.overrideFile`, which restores or removes the file when
the block ends, and assert that the server skin is never written to disk.

### Example: config UI round trip to the server

[NameChangeClientTest][npc-name] types a new name in the config UI, saves it, waits until the
entity the client sees carries it, and reopens the screen:

```java
@Test
@DisplayName("Saved name reaches the server and is shown after reopening")
void savedNameSurvivesReopen() {
  UUID testNpc = spawnTestNpc();
  openMainConfiguration(testNpc);

  client.type(NAME_FIELD, NEW_NAME, true);
  assertTrue(isEnabledWidget(SAVE_BUTTON), "Save stays disabled after changing the name");

  client.click(SAVE_BUTTON, MAIN_CONFIGURATION_SCREEN_ID);
  client.awaitEntity(
      Parameters.of("type", TEST_NPC_TYPE),
      entity -> entity.customName().equals(Optional.of(NEW_NAME)));
  client.closeScreen();
  client.await(Until.noScreen());
  openMainConfiguration(testNpc);

  assertEquals(NEW_NAME, client.findWidget(NAME_FIELD).orElseThrow().string("value"));
  client.saveScreenshot("reopened");
}
```

A screen can show a new value that never reached the server. This test only passes when the value
went through the network, came back to the client entity, and shows up again in a new screen.

### Example: every configuration screen opens and renders

[ConfigurationNavigationClientTest][npc-navigation] clicks each main configuration button and
takes a screenshot of the screen it opens:

```java
@ParameterizedTest(name = "{0}")
@ValueSource(strings = {"equipment", "inventory", "position", "rotation", "scaling"})
@DisplayName("Main configuration button without sub pages opens and renders its screen")
void buttonOpensConfigurationScreen(String buttonLabel) {
  openMainConfiguration(spawnTestNpc());

  By button = configurationButton(buttonLabel);
  Assumptions.assumeTrue(isEnabledWidget(button), buttonLabel + " is not available for this NPC");

  String openedScreenId = clickAndAwaitScreenChange(button);
  assertTrue(
      openedScreenId.startsWith("de.markusbordihn.easynpc."),
      buttonLabel + " opened " + openedScreenId);
  client.saveScreenshot(buttonLabel);
}
```

A disabled button skips the case instead of failing it. Because the shared client has
`withLayoutChecksOnScreenshot()`, each screenshot also records layout findings for that screen.

## Easy Mob Farm

Easy Mob Farm is a single Gradle build with `Common`, `Fabric` and `Forge`.

### Build setup

The root [build.gradle][farm-build] uses the same guarded `buildscript` block as Easy NPC and
applies the plugin without options:

```groovy
if (clientRuntimeTestPluginAvailable) {
  apply plugin: 'de.markusbordihn.clientruntimeinterfacetoolkit.client-test'
}
```

[Forge/build.gradle][farm-forge] defines the `clientTest` run the same way as Easy NPC. It also
puts the mods of the automation tests on the runtime class path:

```groovy
// Create: Integration
compileOnly fg.deobf("curse.maven:create-328085:7178761")
runtimeOnly fg.deobf("curse.maven:create-328085:7178761")

// Sophisticated Storage: Automation client test
runtimeOnly fg.deobf("curse.maven:sophisticated-core-618298:8705513")
runtimeOnly fg.deobf("curse.maven:sophisticated-storage-619320:8719374")
```

The plugin adds the toolkit mod to the loader runtime only for client test runs. Easy Mob Farm
checks that nothing of it ends up in a release jar. `verifyProductionJars` runs as part of
`fullCheck`:

```groovy
tasks.register('verifyProductionJars') {
  description = 'Checks that release jars contain no game or client test code or resources.'
  dependsOn ':Common:jar', ':Fabric:remapJar', ':Forge:reobfJar'
  doLast {
    // for each entry of each jar:
    if (entryName.contains('/gametest/') || entryName.contains('/clienttest/')
        || entryName.contains('/gametest.') || entryName.startsWith('org/junit/')
        || entryName.startsWith('org/mockito/')
        || entryName.startsWith('de/markusbordihn/clientruntimeinterfacetoolkit/')) {
      throw new GradleException("Test content in ${archiveFile.name}: ${entry.name}")
    }
  }
}
```

### Test structure

[ClientTestBase][farm-base] registers the shared client. It writes a test configuration into the
game directory before the client starts, so capture cards always drop and farms finish faster:

```java
private static GameClientBuilder configureLaunch(GameClientBuilder builder) {
  writeTestConfiguration();
  return builder
      .withSuiteName("Easy Mob Farm")
      .withWindowSize(1280, 720)
      .withGuiScale(2)
      .withAllowedCommands("item", "clear")
      .withWorld()
      .withRenderProfile(
          Parameters.of("preset", "deterministic")
              .with("dayTime", NOON)
              .with("weather", "clear")
              .with("hud", "hidden"))
      .withLayoutChecksOnScreenshot(
          LAYOUT_CHECKS_IGNORING_ICON_BUTTON_TEXT_OVERFLOW.toArray(String[]::new));
}

private static void writeTestConfiguration() {
  String gameDirectory = System.getProperty(GameClientBuilder.GAME_DIRECTORY_PROPERTY, "");
  // writes mob_capture_card.cfg (drop chance 1.0) and mob_farm.cfg (farmProgressingTime=1000)
  // into config/easy_mob_farm/
}

@AfterEach
void resetScene() {
  client.resetScene();
}
```

The `deterministic` render profile with noon, clear weather and a hidden HUD keeps screenshots
stable ([Render Settings and Input](Render-Settings-and-Input)). The layout checks leave out text
overflow, because icon buttons would report it. `resetScene()` after every test removes entities
and dropped items within 64 blocks, clears the inventory and effects and restores health and food,
so the next test starts clean in the shared world.

The base class also builds a stone platform at y 100 with `client.fill`, places farm blocks with
`client.setBlock` and opens them with `client.openBlockScreen`.

[AutomationClientTestBase][farm-auto] extends it for tests with other mods. It raises the timeout
to two minutes, places saved stages from `src/clientTest/resources/structures/` and fills farms
through `/item replace`.

### Example: every farm screen has a clean layout

[MobFarmScreenClientTest][farm-screen] opens the screen of each farm type and asserts a clean
layout:

```java
@ParameterizedTest(name = "{0}")
@ValueSource(strings = {"animal_plains_farm", "bee_hive_farm", /* ... */ "swamp_farm"})
@DisplayName("Mob farm screen opens with a clean layout")
void mobFarmScreenOpensWithCleanLayout(String farmId) {
  openFarm(farmId);

  client.assertState(
      Until.layoutClean(LAYOUT_CHECKS_IGNORING_ICON_BUTTON_TEXT_OVERFLOW, List.of()));
  client.saveScreenshot(farmId);
}

@Test
@DisplayName("Redstone mode button cycles through all modes and back")
void redstoneModeButtonCyclesThroughAllModes() {
  openFarm("animal_plains_farm");

  for (int step = 0; step < REDSTONE_MODES_IN_CYCLE_ORDER.size(); step++) {
    String nextRedstoneMode =
        REDSTONE_MODES_IN_CYCLE_ORDER.get((step + 1) % REDSTONE_MODES_IN_CYCLE_ORDER.size());
    client.click(redstoneModeButton(REDSTONE_MODES_IN_CYCLE_ORDER.get(step)));
    client.widget(redstoneModeButton(nextRedstoneMode));
  }
}
```

Unlike `withLayoutChecksOnScreenshot`, `Until.layoutClean` fails the test. Overlapping or
off-screen widgets and raw translation keys in any of the 13 farm screens break the build. The
second test finds the button by the translation key of each mode, so it fails when a click does not
switch to the next mode.

### Example: farm blocks render in the world

[MobFarmRenderClientTest][farm-render] places all farm blocks in a row and takes one screenshot:

```java
@Test
@DisplayName("All mob farm blocks render in view without crashing the client")
void mobFarmBlocksRenderInView() {
  enterTestArea(VIEW_PITCH);
  int firstFarmX = -FARM_IDS.size() / 2;
  for (int i = 0; i < FARM_IDS.size(); i++) {
    placeFarm(FARM_IDS.get(i), firstFarmX + i, FARM_ROW_Z);
  }

  client.await(Until.ticksElapsed(RENDER_TICKS), Until.worldLoaded(true));
  client.saveScreenshot("mob_farms");
}
```

The test has no assertion of its own. It passes when the client renders all farm blocks for 40
ticks without crashing, and the screenshot is kept for review.

### Example: automation with another mod

[CreateAutomationClientTest][farm-create] only runs when Create is loaded. It places a saved stage
and three working farms and waits until a comparator next to the target chest is powered:

```java
@EnabledIfModLoaded("create")
class CreateAutomationClientTest extends AutomationClientTestBase {

  @Test
  @DisplayName("Create mechanical arm moves belt results of three farms into a chest")
  void beltCarriesResultsOfThreeFarms() {
    placeStageAtSavedOrigin(CREATE_BELT_STAGE);
    placeWorkingFarm("animal_plains_farm", "chicken", -2, BELT_FARM_Y, SCENE_Z);
    placeWorkingFarm("animal_plains_farm", "cow", 0, BELT_FARM_Y, SCENE_Z);
    placeWorkingFarm("animal_plains_farm", "sheep", 2, BELT_FARM_Y, SCENE_Z);

    awaitAllResults(
        "automation_create_belt", 0, BELT_FARM_Y, SCENE_Z,
        comparatorPowered(ARM_CHEST_X, GROUND_Y, SCENE_Z - 1));
    captureShowcase("automation_create_belt");
  }
}
```

The comparator is a cheap signal that items arrived, read with `Until.blockState`. When the wait
times out, `awaitAllResults` first saves a screenshot of the stage and of the opened farm screen,
then rethrows, so the failed run shows where the items stopped.

## Other mods

These suites each show something the two mods above do not. Start with the files in the last
column; the rest of each suite sits in the same folder.

| Mod | What the tests show | Files |
|-----|---------------------|-------|
| [Modular Structure Workspace][msw] | Editor workflows of a structure building mod: a sand castle installed from a structure file is changed, quick-saved and reopened, leaving without a save keeps the file unchanged, and key bindings rewrite the overlay settings file. It has the largest helper layer of these mods: `ClientSession` bundles `Await`, `Mouse`, `Aim`, `WidgetTree`, `SavedFiles` and more, because the tests wait on the mod's own files and editor state. `ScreenshotAssertions` measures the noise between two still frames and only counts a change above it. | [ClientTestBase][msw-base], [ScreenshotAssertions][msw-screenshot], [SandCastleTest][msw-castle], [ClientPersistenceTest][msw-persistence] |
| [Easy Model Entities][eme] | Animations and display options of model entities: a held clip stops on its last frame, a looping clip keeps moving, damage and death show their overlays, and opacity, light level and texture overrides change the picture. The `ClientTestBase` freezes a summoned model and compares fixed screen regions, the whole model or only its legs, with a pixel tolerance against a retained frame. | [ClientTestBase][eme-base], [AnimationClientTest][eme-animation], [ScarecrowClientTest][eme-scarecrow] |
| [Scrap Tech Modular Multitool][stm] | Tool modes and HUD while aiming at blocks, the multitool menu with module switches, battery slot and HUD layout editor, and first-person animations saved as 12 screenshots in a row while attack is held. The `ClientTestBase` places the mod's `gametest.*` structures as scenes, builds the item NBT for tool, battery and modules, and opens the menu by using the item while `holdBinding` keeps sneak pressed. | [ClientTestBase][stm-base], [ToolModeClientTest][stm-mode], [MultitoolScreenClientTest][stm-screen], [HandAnimationClientTest][stm-hand] |
| [Adaptive Performance Tweaks][apt] | One long benchmark run with `RuntimeProfile.BENCHMARK` instead of many small tests. The test starts the mod's benchmark, polls `logs/latest.log` until the report is saved, and asserts that the diagnostics find no orphaned entities and that no stack frame of the mod was logged. A second run, `clientBenchmark`, runs the full benchmark through a system property and stays out of `allClientTests`. | [BenchmarkClientTest][apt-benchmark], [clientTest.gradle][apt-gradle] |

[npc-core-build]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/core/build.gradle
[npc-ui-build]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/config-ui/build.gradle
[npc-core-forge]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/core/Forge/build.gradle
[npc-ui-fabric]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/config-ui/Fabric/build.gradle
[npc-core-base]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/core/Common/src/clientTest/java/de/markusbordihn/easynpc/clienttest/ClientTestBase.java
[npc-ui-base]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/config-ui/Common/src/clientTest/java/de/markusbordihn/easynpc/configui/clienttest/ClientTestBase.java
[npc-dialog]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/core/Common/src/clientTest/java/de/markusbordihn/easynpc/clienttest/DialogScreenClientTest.java
[npc-skin]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/core/Common/src/clientTest/java/de/markusbordihn/easynpc/clienttest/SkinTypeRenderClientTest.java
[npc-name]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/config-ui/Common/src/clientTest/java/de/markusbordihn/easynpc/configui/clienttest/NameChangeClientTest.java
[npc-navigation]: https://github.com/MarkusBordihn/BOs-Easy-NPC/blob/1.20.1/config-ui/Common/src/clientTest/java/de/markusbordihn/easynpc/configui/clienttest/ConfigurationNavigationClientTest.java
[farm-build]: https://github.com/MarkusBordihn/BOs-Easy-Mob-Farm/blob/1.20.1/build.gradle
[farm-forge]: https://github.com/MarkusBordihn/BOs-Easy-Mob-Farm/blob/1.20.1/Forge/build.gradle
[farm-base]: https://github.com/MarkusBordihn/BOs-Easy-Mob-Farm/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymobfarm/clienttest/ClientTestBase.java
[farm-auto]: https://github.com/MarkusBordihn/BOs-Easy-Mob-Farm/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymobfarm/clienttest/AutomationClientTestBase.java
[farm-screen]: https://github.com/MarkusBordihn/BOs-Easy-Mob-Farm/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymobfarm/clienttest/MobFarmScreenClientTest.java
[farm-render]: https://github.com/MarkusBordihn/BOs-Easy-Mob-Farm/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymobfarm/clienttest/MobFarmRenderClientTest.java
[farm-create]: https://github.com/MarkusBordihn/BOs-Easy-Mob-Farm/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymobfarm/clienttest/CreateAutomationClientTest.java
[msw]: https://github.com/MarkusBordihn/BOs-Modular-Structure-Workspace/tree/1.20.1/Common/src/clientTest/java/de/markusbordihn/modularstructureworkspace/clienttest
[msw-base]: https://github.com/MarkusBordihn/BOs-Modular-Structure-Workspace/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/modularstructureworkspace/clienttest/ClientTestBase.java
[msw-screenshot]: https://github.com/MarkusBordihn/BOs-Modular-Structure-Workspace/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/modularstructureworkspace/clienttest/ScreenshotAssertions.java
[msw-castle]: https://github.com/MarkusBordihn/BOs-Modular-Structure-Workspace/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/modularstructureworkspace/clienttest/SandCastleTest.java
[msw-persistence]: https://github.com/MarkusBordihn/BOs-Modular-Structure-Workspace/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/modularstructureworkspace/clienttest/ClientPersistenceTest.java
[eme]: https://github.com/MarkusBordihn/BOs-Easy-Model-Entities/tree/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymodelentities/clienttest
[eme-base]: https://github.com/MarkusBordihn/BOs-Easy-Model-Entities/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymodelentities/clienttest/ClientTestBase.java
[eme-animation]: https://github.com/MarkusBordihn/BOs-Easy-Model-Entities/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymodelentities/clienttest/AnimationClientTest.java
[eme-scarecrow]: https://github.com/MarkusBordihn/BOs-Easy-Model-Entities/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/easymodelentities/clienttest/ScarecrowClientTest.java
[stm]: https://github.com/MarkusBordihn/BOs-Scrap-Tech-Modular-Multitool/tree/1.20.1/Common/src/clientTest/java/de/markusbordihn/scraptechmultitool/clienttest
[stm-base]: https://github.com/MarkusBordihn/BOs-Scrap-Tech-Modular-Multitool/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/scraptechmultitool/clienttest/ClientTestBase.java
[stm-mode]: https://github.com/MarkusBordihn/BOs-Scrap-Tech-Modular-Multitool/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/scraptechmultitool/clienttest/ToolModeClientTest.java
[stm-screen]: https://github.com/MarkusBordihn/BOs-Scrap-Tech-Modular-Multitool/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/scraptechmultitool/clienttest/MultitoolScreenClientTest.java
[stm-hand]: https://github.com/MarkusBordihn/BOs-Scrap-Tech-Modular-Multitool/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/scraptechmultitool/clienttest/HandAnimationClientTest.java
[apt]: https://github.com/MarkusBordihn/BOs-Adaptive-Performance-Tweaks/tree/1.20.1/Common/src/clientTest/java/de/markusbordihn/adaptiveperformancetweaks/clienttest
[apt-benchmark]: https://github.com/MarkusBordihn/BOs-Adaptive-Performance-Tweaks/blob/1.20.1/Common/src/clientTest/java/de/markusbordihn/adaptiveperformancetweaks/clienttest/BenchmarkClientTest.java
[apt-gradle]: https://github.com/MarkusBordihn/BOs-Adaptive-Performance-Tweaks/blob/1.20.1/gradle/tasks/clientTest.gradle
