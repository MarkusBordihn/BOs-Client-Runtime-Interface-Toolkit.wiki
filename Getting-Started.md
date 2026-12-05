# Getting Started

This page takes a multi-loader mod from no toolkit to its first passing client test. It covers
installing the toolkit, applying the Gradle plugin and writing the first tests.

A mod tests its own client side with ordinary JUnit 5 tests. The test runner ships in the mod jar
and as a separate `testrunner` jar; there is no external runner and no scenario format. The client
test Gradle plugin sets up the test source set, the toolkit in the development client, the run and
the test tasks.

## Get the toolkit into Maven Local

The plugin and the runner resolve the toolkit from Maven Local only. Clone the repository, check
out the branch of your Minecraft version and build the core:

```shell
./gradlew -p core build
```

The build ends with `publishToMavenLocal` and installs the Fabric, Forge and Common jars, the
`testrunner` jar and the plugin `client_runtime_interface_toolkit-gradle-plugin-1.20.1`.

## Apply the plugin

The plugin belongs into the root project of a multi-loader build with a `:Common` project and the
loader projects `:Fabric` and `:Forge`. It reads `minecraft_version`, `mod_name` and `mod_id` from
`gradle.properties`.

```groovy
// build.gradle of the root project
buildscript {
  repositories {
    mavenLocal {
      content {
        includeGroup 'de.markusbordihn.clientruntimeinterfacetoolkit'
      }
    }
  }
  dependencies {
    classpath 'de.markusbordihn.clientruntimeinterfacetoolkit:'
        + "client_runtime_interface_toolkit-gradle-plugin-${minecraft_version}:2.3.0"
  }
}

apply plugin: 'de.markusbordihn.clientruntimeinterfacetoolkit.client-test'
```

The plugin is published without a plugin marker, so a `plugins { id ... }` block needs a
`useModule` mapping in `settings.gradle`, as the add-on does in `addon/settings.gradle`. A build
that should still work on a machine without the toolkit puts the plugin on the classpath only when
it exists in Maven Local; [Examples](Examples#build-setup) shows that guard.

On Fabric the plugin creates the `clientTest` run itself. On Forge, add it next to `client`:

```groovy
// Forge/build.gradle
minecraft {
  runs {
    clientTest {
      parent minecraft.runs.client
      workingDirectory project.file('run/clienttest')
    }
  }
}
```

The working directory must match `clientRuntimeTest.gameDirectory` (default `run/clienttest`).
The plugin warns when the Forge `clientTest` run is missing.

The plugin adds a `clientTest` source set to `:Common` with the test runner, JUnit 5.10.2 and Gson.
It puts the toolkit on the loader's runtime classpath for a client test run only, unless the
project already declares it, so the mod needs no toolkit dependency of its own. It registers the
test task `clientTest` in every loader project and `allClientTests` in the root, and makes an
existing `fullCheck` task depend on it. When the toolkit jars of its version are not in Maven
Local, it skips all of this with a notice.

Tests go into `Common/src/clientTest/java`. Run them with:

```shell
./gradlew allClientTests
./gradlew :Fabric:clientTest
```

Each run first empties its game directory, except the Fabric remap cache and the loader
configuration, so every run starts a fresh client. See [Test Runner](Test-Runner) for the run
options.

## A first test

```java
class OptionsScreenTest {

  @RegisterExtension
  static final GameClientExtension CLIENT =
      GameClientExtension.shared(builder -> builder.withWindowSize(854, 480));

  @Test
  void optionsScreenShowsVideoSettings() {
    CLIENT.clickAndAwaitScreen(By.translationKey("menu.options"));
    CLIENT.assertState(
        Until.screen("minecraft:options"),
        Until.widgetPresent(By.translationKey("options.video")));
    CLIENT.assertLayoutClean();
    CLIENT.saveScreenshot("options");
  }
}
```

The test starts a client at the title screen, opens the options, checks that the _"Video
Settings..."_ button is there and nothing overlaps or sticks out, and saves a screenshot. On the
Fabric run it lands in `.client_test/fabric-clientTest/screenshots/` as
`OptionsScreenTest/optionsScreenShowsVideoSettings-options-01.png`. Translation keys find a widget
in every language; `By.text("Options...")` works too, but only in English.

## One client for the whole run

```java
class MyModScreenTest {

  @RegisterExtension
  static final GameClientExtension CLIENT =
      GameClientExtension.shared(
          builder ->
              builder.withWorld(
                  WorldSetup.creative()
                      .withType(WorldType.VOID)
                      .withGameRule("randomTickSpeed", 0)));

  @Test
  void settingsScreenOpensWithItsKey() {
    CLIENT.pressBindingAndAwaitScreen("key.mymod.settings");
    CLIENT.assertState(Until.screenInstanceOf("com.example.mymod.client.SettingsScreen"));
    CLIENT.click(By.fromPackage("com.example.mymod").and(By.text("Reset")));
  }
}
```

`GameClientExtension.shared()` starts one client for the whole test run and hands it to every test
class. `withWorld` makes it load a void creative world before the tests of this class. The class
that starts the client decides its launch options, such as window size, allowed commands and
resource packs; the other classes still bring their own world, render settings and window. Keep
the launch options in one shared method, as the add-on does; they are listed under
[Starting the client](Test-Runner#starting-the-client).

## Without the plugin

The runner reads its launch from system properties, so a plain `test` task works as well. The mod
then adds the toolkit to its development client itself, and the runner from Maven Local to its
tests:

```groovy
dependencies {
  testImplementation 'de.markusbordihn.clientruntimeinterfacetoolkit:'
      + "client_runtime_interface_toolkit-common-${minecraft_version}:2.3.0:testrunner"
  testImplementation 'org.junit.jupiter:junit-jupiter:5.10.2'
  testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
  testRuntimeOnly 'com.google.code.gson:gson:2.10'
}

test {
  useJUnitPlatform()
  systemProperty 'clientruntime.projectDirectory', rootProject.projectDir.absolutePath
  systemProperty 'clientruntime.runTask', ':Fabric:runClient'
  systemProperty 'clientruntime.gameDirectory', project(':Fabric').file('run').absolutePath
  systemProperty 'clientruntime.loader', 'fabric' // or 'forge', 'neoforge'
}
```

`clientruntime.runTask` needs `clientruntime.projectDirectory` and `clientruntime.gameDirectory`.
Without `clientruntime.runTask`, `shared()` attaches to a client you started by hand, and skips the
tests when there is none. `-Dclientruntime.sessionFile` names that client's
`config/client_runtime_interface_toolkit/session.json`.

## The entry points

| Entry point                                 | Use                                                        |
|---------------------------------------------|------------------------------------------------------------|
| `GameClient.launch()`                       | A builder for a client that the runner starts.             |
| `GameClient.attach()`                       | A builder for a client that is already running.            |
| `GameClient.launchFromSystemProperties()`   | A builder from the system properties above.                |
| `GameClientExtension.shared()`              | One client in the JUnit lifecycle for the whole run.       |
| `GameClientExtension.attachIfAvailable()`   | Attaches to the client named by `clientruntime.sessionFile` and skips without one. |
| `GameClientExtension.of(builder)`           | One client for one test class, with a builder of your own. |

`GameClient` speaks the API without JUnit; `GameClientExtension` is a `GameClient` in the JUnit
lifecycle, and a test method can also take a `GameClient` parameter.

`ModpackSmokeTest` is a ready test class a modpack author extends. It checks status, contract, mod
loading warnings, the screen state and a screenshot:

```java
class PackSmokeTest extends ModpackSmokeTest {

  @RegisterExtension
  static final GameClientExtension CLIENT = GameClientExtension.shared();

  @Override
  protected GameClient client() {
    return CLIENT;
  }
}
```

[Examples](Examples) shows how Easy NPC and Easy Mob Farm set up and write their client tests.

Next: [Test Runner](Test-Runner).
