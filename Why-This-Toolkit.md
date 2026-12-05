# Why this toolkit exists

I maintain several Minecraft mods, among them [Easy NPC][easy-npc] and [Easy Mob Farm][easy-mob-farm],
for Fabric, Forge and NeoForge and for more than one Minecraft version. A change in one place can
break a screen, a loader or the combination with another mod somewhere else. Checking all mods in
all combinations by hand takes around four hours for a single pass. Nobody does that after every
change, and so things broke that I never touched.

Before, I paid play testers on Fiverr for part of this, and I still do when I want honest feedback on how a new feature feels. A tester tells you whether something is fun or
confusing. What I needed in addition was a way to know, after every change, that nothing else broke.
That is what this toolkit does. I used it internally on my own mods for months before releasing it.

## What it is used for

- **Regression tests.** Tests open every screen, switch every tab, press every button and check
  what the client shows, on every loader, after every change.
- **Troubleshooting.** A bug report becomes a test: walk to a spot, open a menu, click, type, and
  see where it goes wrong. Each run keeps screenshots, logs and an evidence bundle, so you look at
  what happened instead of guessing.
- **What players actually do.** Players walk from one point to another, right-click a block or an
  NPC, open a chest, pick an option, type a name. A test does the same steps with a real client and
  checks the result.
- **Watching a run later.** With the [add-on](Addon), a test is recorded with OBS, with a marker at
  every checkpoint and a pointer that shows where the test clicked. You watch the failing part
  instead of reading through logs, compare two runs after a change, or attach the video to an
  issue. A camera can follow an NPC while it walks, because a fixed view loses it at the first
  corner. The recordings are test evidence, not cinematic footage; for that, use
  [ReplayMod](https://www.replaymod.com/).

## What unit tests and game tests miss

Unit tests check logic in a plain JVM. Game tests run on a dedicated server and check blocks,
entities and server logic. Both stay the right tool for that, but neither opens a screen, renders an
entity or presses a key. Many bugs only show on a real client:

- A button sits outside the screen at a smaller window size or another GUI scale.
- A label shows its translation key instead of the text.
- A model renders invisible, too small or facing the wrong way.
- A key binding or a right-click opens nothing.
- A value is saved on the server but the screen shows the old one after reopening.
- Everything works on Fabric and fails on Forge.

## How much time it saves

- One full pass by hand, all mods on all loaders: around four hours.
- Easy NPC: 119 client tests per loader, Fabric and Forge side by side, in about 7 minutes.
- The Easy NPC configuration UI: 87 client tests in about 5 minutes.

The runs need nobody in front of the screen. The bigger gain is that the tests run after every change, not only before a release. A broken
screen shows up the same day, while the change is still fresh.

## What it is not

The toolkit is built for testing your own mods, servers and worlds, not for playing.

- **Not a cheat or a bot.** It gives no advantage on other people's servers and is not meant for
  auto farming or AFK play. Nothing in it decides on its own: every click, key press and wait is a
  step that someone wrote into a test or a timeline, and it runs the same way every time.
- **Your own computer only.** The client listens on `127.0.0.1` only, with a secret that changes on
  every start.
- **Always visible.** An overlay shows whenever the client can be controlled. The **Pause** key or
  _"Disconnect toolkit"_ in the pause menu turns it off until Minecraft is restarted.
- **Servers have to agree.** On a multiplayer server the toolkit only reads what the player sees.
  Input, menu clicks and commands need the server's consent: the toolkit mod on a Fabric or Forge
  server, or the Paper plugin on a Paper server. A local offline test server is allowed on its own.
  See [Multiplayer](Multiplayer).
- **Not a replacement for play testers.** It tells you that something still works, not whether it
  is fun.

Feature requests that weaken these protections will not be accepted.

## Feedback

Bugs, crashes and ideas go to the [issue tracker][issues]. The Paper plugin is new, so reports from
real Paper servers are especially welcome.

[easy-npc]: https://www.curseforge.com/minecraft/mc-mods/easy-npc

[easy-mob-farm]: https://github.com/MarkusBordihn/BOs-Easy-Mob-Farm

[issues]: https://github.com/MarkusBordihn/BOs-Client-Runtime-Interface-Toolkit/issues
