# Test Runner

This page covers everything between `gradlew allClientTests` and the result: the plugin options,
how the runner starts the client, the world your tests get and what happens around every test.
Set up the plugin with [Getting Started](Getting-Started) first.

## Gradle plugin options

The plugin reads the `clientRuntimeTest` block of the root project:

```groovy
clientRuntimeTest {
  errorLogMarkers = ['My Mod', 'my_mod']
  testTimeoutSeconds = 120

  runs {
    clientTest {
      systemProperty 'mymod.feature', 'on'
    }
    clientScreenTest {
      description = 'Runs the screen tests against a fresh client.'
      includeTests 'com.example.mymod.clienttest.screen.*'
      inAllClientTests = false
    }
  }
}
```

| Option                  | Default                 | What it does                                 |
|-------------------------|-------------------------|----------------------------------------------|
| `loaders`               | `Fabric`, `Forge`       | Loader projects that get tests, if present.  |
| `gameDirectory`         | `run/clienttest`        | Game directory, per loader project.          |
| `errorLogMarkers`       | `mod_name` and `mod_id` | `ERROR`/`FATAL` lines with one fail the run. |
| `testTimeoutSeconds`    | `60`                    | Time limit of every test method.             |
| `reusePassedRunMinutes` | `60`                    | How long a passed run is reused.             |

A passed run is reused while the mod's runtime classpath and the test classes stay the same.

Without `runs`, the plugin creates one run named `clientTest`. Every run becomes a test task of
that name in each loader project, an aggregate `all<Run>s` in the root (`allClientTests` for the
default run) and a log check task `<run>Log`. Inside `runs`, each run takes these settings:

| Setting                      | What it does                                                         |
|------------------------------|----------------------------------------------------------------------|
| `description`                | Description of the test task.                                        |
| `systemProperty(key, value)` | Sets a system property of the test JVM.                              |
| `includeTests(pattern)`      | Runs only the matching test classes.                                 |
| `inAllClientTests`           | Whether `allClientTests` runs it, default `true`.                    |
| `loadersInSequence`          | Finishes one loader before the next one starts, default `false`.     |
| `reusePassedRunMinutes`      | Overrides the extension value for this run.                          |
| `scenario`                   | A built-in world the toolkit creates on start (`hotbar`, `input`).   |

Most mods use `withWorld` instead of `scenario`, see [The test world](#the-test-world). On Fabric
the `clientTest` loader run the plugin creates passes `scenario` to the client. On Forge your own
`clientTest` run (see [Getting Started](Getting-Started)) has to pass it on:

```groovy
property 'clientruntime.testScenario',
    (project.findProperty('clientruntime.testScenario') ?: '').toString()
```

`gameTestArtifacts(projectPath, taskName, runDirectory)` adds a game test task to the same report
and artifact folder.

After a run, the log check fails it for a crash report, an error line with a marker, a mod loading
warning, a `session.json` the client left behind, or a session secret in the log.

## Starting the client

The runner starts `gradlew --console=plain <runTask>` itself; with the plugin that is
`:<Loader>:runClientTest`. A client still running in the same game directory is stopped first, and
closing stops the whole process tree, Gradle included. A client that crashes or exits drops the
connection at once instead of letting the next request time out.

A launched client runs with `runtime_profile=test`, a free port and raised request limits, see
[Configuration](Configuration#request-limits). On connect the runner checks the client's API
contract and fails with `IncompatibleClientException` when the client lacks a command the runner
was built for.

These builder options configure a client the runner launches. They also work inside
`shared(builder -> ...)`:

| Option                                 | What it does                                   |
|----------------------------------------|------------------------------------------------|
| `withWindowSize(width, height)`        | Window size of the client.                     |
| `withGuiScale(scale)`                  | GUI scale, `0` is automatic.                   |
| `withRuntimeProfile(RuntimeProfile)`   | Another profile than `TEST`.                   |
| `withResetProfileOnStart(boolean)`     | Sets `reset_profile_on_start`.                 |
| `withPort(port)`                       | A fixed port instead of a free one.            |
| `withAllowedCommands("tp", "give")`    | Sets `command_allowlist`.                      |
| `withConfiguration(key, value)`        | Any other key of `toolkit.properties`.         |
| `withResourcePack(Path)`               | Copies a zip or folder into `resourcepacks/`.  |
| `withEnvironmentVariable(name, value)` | Environment of the launched process.           |

The keys are described in [Configuration](Configuration). An attached client is already
configured: these options throw on `GameClient.attach()`, except `withEnvironmentVariable`, and
`shared()` ignores them with a warning on a client it did not launch.

Timeouts and closing apply to launched and attached clients alike:

| Option                          | Default                                        |
|---------------------------------|------------------------------------------------|
| `withStartupTimeout(Duration)`  | 3 minutes until the client answers.            |
| `withRequestTimeout(Duration)`  | 30 seconds per request.                        |
| `withWaitTimeout(Duration)`     | 30 seconds per wait without its own timeout.   |
| `withShutdownTimeout(Duration)` | 30 seconds for the client to stop.             |
| `withQuitOnClose(boolean)`      | On for a launched client, off for an attached. |

A launch with `withLoader(Loader.FORGE)` or `Loader.NEOFORGE` also writes `versionCheck = false`
into `config/fml.toml`, plus the size of `withWindowSize`, because the early loading window ignores
`options.txt`. The plugin and `clientruntime.loader` set the loader.

`withResourcePack` only copies the pack. Select it with `resources.packs.select` as `file/<name>`;
the selection lasts until the last session closes and never reaches `options.txt`.

## The test world

`withWorld(WorldSetup)` makes sure a world is loaded whenever a test class opens its session.
`WorldSetup.creative()`, `survival()`, `adventure()` and `spectator()` describe a peaceful flat
world, changed with `withType` (`FLAT`, `VOID`, `NORMAL`), `withDifficulty`, `withSeed` and
`withGameRule`. A new world never replaces an existing save.

`ensureWorld`, `leaveWorld` and `recreateWorld` do the same by hand. `recreateWorld` always
creates a new world. `ensureWorld` keeps a loaded world only when its difficulty matches the setup
and, for the world the runner created last, its type and the named seed match as well; any other
world is left and a new one is created.

A kept world gets the game mode and the game rules of the setup, and a falling player goes back to
the first spot they stood on. `ensureWorld` and `recreateWorld` wait until the player stands, swims
or flies. `ensureWorld` refuses to run while the client is on a multiplayer server.

`openWorld(name)` and `openWorldByLevelId(levelId)` open a saved singleplayer world, such as a
prepared showcase map, and `reopenWorld()` leaves the loaded world and enters it again, for example
in the middle of a recording. All three leave a loaded world first, wait until the player is in the
world and pin the session's world values. `savedWorlds()` lists the saves with name, game mode,
version and `availability`; a world that is `locked`, `incompatible`, `needs_conversion` or saved by
a `newer_version` is refused instead of being opened. Two saves sharing a name are refused by name;
open one of them by level id.

Without its own value, the runner turns `sendCommandFeedback` and `doMobSpawning` off. The latter
only stops natural spawning; spawn eggs, `/summon` and spawners still work. A wait for an entity to
appear that times out mentions this once per run.

## Around every test

Tests share one client, so the runner cleans up after each of them. It closes all screens down to
the game or the title screen, releases held input and returns the settings the test changed
through `renderSettings` to the session defaults. Entities from `spawnEntity` and areas from `fill`
are removed as well.

Chat, toasts and the item list of EMI, JEI or REI stay hidden for the whole session, so they never
reach a screenshot. Every world
the session uses stays at a clear noon: `dayTime` 6000, `weather` `clear`, `daylightCycle` and
`weatherCycle` off. These world values are pinned again after `ensureWorld`, `recreateWorld` and
every test.

Every test also runs inside an evidence run (`run.begin`/`run.end`). A failed test copies its
bundle to `<TestClass>/<test>-evidence/` next to the screenshots and names the folder in the
failure. Parallel tests share one client, so only the first of them gets a run.

These builder options change what happens around a test:

| Option                           | What it does                                                 |
|----------------------------------|--------------------------------------------------------------|
| `withRenderSettings(Parameters)` | Overrides single session defaults.                           |
| `withRenderProfile(Parameters)`  | Applies `render.profile` again after every session opens.    |
| `withWindow(WindowState)`        | Applies the window state again after every session opens.    |
| `withoutResetBetweenTests()`     | Keeps screens, held input and render settings between tests. |
| `withoutRunEvidence()`           | Runs no evidence run; needed by tests calling `run.begin`.   |
| `withCommandSettleTicks(ticks)`  | Ticks `runCommand` waits without an effect, default 5.       |

The render profile ends with the session, which is why `withRenderProfile` applies it again. A
profile naming `dayTime` or `weather` overrides the clear noon as well, and `daylightCycle` `true`
in `withRenderSettings` gives a running clock. Without the reset between tests, spawned entities
and filled areas are still removed.

`@EnabledIfModLoaded("modid")` and `@EnabledIfCommand("command")` on a class or method skip a test
when the connected client lacks the mod or the command.

## Naming a run

```java
@RegisterExtension
static final GameClientExtension CLIENT =
    GameClientExtension.shared(builder -> builder.withSuiteName("Easy NPC config-ui"));
```

`withSuiteName` (or `-Dclientruntime.suiteName`, which the plugin sets to the loader name) and the
running test name the session. The banner of the client shows `<suite> · <TestClass> · <test>`,
follows every test and is cut to 128 characters (`session.label`). It is only a label and grants
nothing.

The extension tracks the running test of each thread, so parallel test methods keep their own name.
`renameTest(String)` renames it for the next screenshots, `beginTest(TestIdentity)` names one by
hand.

## Output, logging and timeouts

The plugin prints one `PASSED`, `SKIPPED` or `FAILED` line per test with the full stack trace of a
failure, and ends the build with a `Test results` block: one row per run (`PASSED`, `FAILED`,
`REUSED` or `NOT RUN`), the reason and location of every failed test, and the paths of its
failures, report and artifacts. With `-q`, only failures are printed. These lines decide the
result, not a word like `Error` elsewhere in the output.

Failures do not stop the remaining tests, because the plugin turns on `--continue`.
`-Pclientruntime.failFast` stops at the first one, and `-Pclientruntime.rerun` runs a passed run
again that would otherwise be reused.

The extension logs every finished test with its duration and the running counts through
`System.Logger` (`GameClientExtension.progress`): passed and skipped as info, failed as error, and a
test over `clientruntime.slowTestSeconds` (default 10) as warning. The start of a test is logged as
debug, and each test class ends with a `STATS` line of its requests. These lines stay in the test
report; `testLogging.showStandardStreams = true` also prints them. The system property
`clientruntime.testProgress=false` turns off the per-test lines.

A wait that times out inside a test fails it as an assertion. The plugin ends every test method
after `testTimeoutSeconds`; a longer test raises it with `@Timeout`. A request the client leaves
unanswered drops the connection: the test that noticed fails with the reason, and the remaining
tests are skipped with `The client was lost: ...`.

## What a run leaves behind

Everything a plugin run leaves behind goes into `.client_test/` in the root project. Add it to
`.gitignore`; it can be deleted at any time. `index.md` lists every run, and each run gets its own
folder `<loader>-<run>`, for example `fabric-clientTest`, holding only its last run.

Each folder holds `run.json`, `summary.md` and, after a failure, `failures.md`. Next to them it
keeps the client's `game.log`, `game-errors.log`, `launch.log`,
`toolkit.properties`, `options.txt` and any crash reports, with session secrets masked. `results/`
holds the JUnit results, `evidence/` the evidence from the client and `screenshots/` the
screenshots of your tests, see [Screenshots and Layout Checks](Screenshots-and-Layout-Checks).

Next: [Helpers and Waits](Helpers-and-Waits).
