# Screenshots and Layout Checks

Screenshots show what a test saw, and frame comparisons tell where on the screen something
changed. The layout checks catch widgets that stick out, overlap, cut off their text or show a raw
translation key.

## Screenshots

```java
@Test
void skinTabShowsThePreview() {
  CLIENT.clickAndAwaitScreen(By.text("Skin"));
  CLIENT.assertLayoutClean();
  CLIENT.saveScreenshot("skin tab");
}
```

`saveScreenshot(label)` writes `<TestClass>/<test>-<label>-NN.png` below the screenshot directory
and returns the path. Without a label, `saveScreenshot()` writes `<test>-NN.png`. The first
screenshot of a name in a run deletes the numbered files an earlier run left behind.

The Gradle plugin sets the screenshot directory to `.client_test/<loader>-<run>/screenshots` in the
root project. Without the plugin it is `.client_test/screenshots` in the working directory of the
test task; two loaders sharing it need a folder each, because file names do not carry the loader.
`withScreenshotDirectory(Path)` or `-Dclientruntime.screenshotDirectory` changes it.

In the path, class, test and label are cut to 40, 40 and 32 characters. A cut name keeps its start
and end around a short hash of the full name, so it stays the same in every run and apart from
other cut names. Characters other than letters, digits, `.`, `_` and `-` become `_`.

The full names go into PNG text chunks instead, next to title, software, capture time, suite,
screen, runtime profile, Minecraft version, loader, toolkit version, window size with GUI scale,
game tick and sequence (`Title`, `Software`, `Creation Time` and `clientruntime.*`). Keeping this
out of the image leaves the pixels comparable. The control overlay never reaches a capture.

| Method                                     | What it does                                          |
|--------------------------------------------|-------------------------------------------------------|
| `saveScreenshot(label, screenshot)`        | Writes a PNG already taken with `screenshot(...)`.    |
| `saveScreenshot(label, ScreenshotOptions)` | Captures with the options below.                      |
| `saveItemRender(label, item, size)`        | Renders one item offscreen on a transparent backdrop. |

`saveScreenshot(label, screenshot)` uses the same naming without capturing again and refuses any
format other than PNG. `saveItemRender` (`capture.item`, 16 to 256 pixels) uses the same naming and
PNG text and needs a loaded world.

| `ScreenshotOptions`                   | What it does                                               |
|---------------------------------------|------------------------------------------------------------|
| `withSpace(Space)`                    | Picks the space, `GUI` (default) or `WINDOW`.              |
| `withMaximumWidth(width)`             | Limits the image width; `0` (default) keeps the size.      |
| `withCropRegion(x, y, width, height)` | Keeps only that region.                                    |
| `withCropToScreen()`                  | Keeps only the panel of the open screen.                   |
| `withParkedCursor(boolean)`           | Parks the cursor in the top left corner first.             |

`withCropToScreen()` (`cropTo: "screen"`) cuts away the world behind the open screen, so rain, mobs
or the day time cannot change the image. It knows the panel of every container screen, such as an
inventory or a chest, and of a mod screen that keeps its panel in `int` fields named `leftPos`,
`topPos`, `imageWidth` and `imageHeight`, as the vanilla containers do. Other screens, such as the
options or the pause screen, have no panel; their image stays whole. The answer's `image.crop` names
the region the image was cut from and is absent for a whole frame. An open recipe book lies outside
the panel and is cut away.

The cursor is only parked while a screen is open. `withScreenshotOptions` on the builder makes the
options the default for `saveScreenshot(label)` and `retainFrame()`.

```java
CLIENT.saveScreenshot(
    "dialog",
    ScreenshotOptions.DEFAULT
        .withCropRegion(40, 20, 240, 160)
        .withMaximumWidth(480)
        .withParkedCursor(true));
```

## Screen changes

A frame comparison answers whether a click changed the right part of the screen. Retain a frame
before the action, then compare the screen after it with that baseline.

| Method                                    | What it does                                             |
|-------------------------------------------|----------------------------------------------------------|
| `retainFrame()`                           | Keeps a baseline frame on the client, returns its id.    |
| `compare(frameId)`                        | Captures a new frame and compares it with the baseline.  |
| `changedAreas(frameId)`                   | Names the parts of a 3x3 grid the change touches.        |
| `assertChangedIn(frameId, ScreenArea...)` | Fails on a change elsewhere or on no change at all.      |

The grid parts are `ScreenArea` values such as `TOP_RIGHT` or `CENTER`.

```java
String baseline = CLIENT.retainFrame();
CLIENT.click(By.role("checkbox", 1));
CLIENT.assertChangedIn(baseline, CompareOptions.DEFAULT.withAwaitStable(3), ScreenArea.CENTER);
```

`compare`, `changedAreas` and `assertChangedIn` take these `CompareOptions`:

| `CompareOptions`                                            | What it does                                |
|-------------------------------------------------------------|---------------------------------------------|
| `withTolerance(tolerance)`                                  | Per color channel, 0 to 255, default 0.     |
| `withRegion(x, y, width, height)`                           | Compares only that region.                  |
| `withRegionToScreen()`                                      | Compares only the baseline's screen panel.  |
| `withAwaitStable(frames)`                                   | Waits for a stable frame first.             |
| `withAwaitChangedRatioAbove`, `withAwaitChangedRatioAtMost` | Waits for a changed ratio first.            |
| `withRetainedFrame(boolean)`                                | Keeps the new frame as a later baseline.    |

`withRegionToScreen()` (`regionTo: "screen"`) uses the screen panel visible in the baseline and
refuses a baseline without one. A baseline taken with `withCropToScreen()` already
compares only the panel.

## Overview sheets

When a test class ends, the runner draws all its screenshots into `overview.png` in the class
folder. At the end of the run, `overview.png` in the screenshot directory shows every screenshot of
the run. Each tile names the test and is marked green for a passed test and red for a failed one.
A failed test's evidence screenshot joins the sheet as well. A sheet holds 96 tiles; further pages
are named `overview-page2.png` and so on.

## Layout checks

`Until.layoutClean()` and `assertLayoutClean()` run four checks on the visible widgets:

| Check               | Finds                                                                |
|---------------------|----------------------------------------------------------------------|
| `outside`           | A widget that does not fit on the screen or into its clipping area.  |
| `overlap`           | Two widgets that overlap.                                            |
| `textOverflow`      | Text wider than its button, cycle button, slider or tab.             |
| `rawTranslationKey` | A text or tooltip that shows a translation key, not its translation. |

Rows scrolled out of a list are not `outside`. `overlap` leaves out lists, containers, images,
clipped widgets, widgets without area and a widget overlapping its own children. `textOverflow`
keeps 2 pixels free on each side and leaves out vanilla `ImageButton` and `PlainTextButton`.

Each finding names the check and the widget, for example
`overlap w:20 at 10,40 20x20 [Checkbox] with w:21 at 10,40 80x20 "Done"`. A widget without text is
named by its class. Text drawn directly onto a screen is no widget and is not checked. The report
lists up to 20 findings and says when the widget list was cut short or an `ignore` id matched no
widget.

`layoutIssues()` returns the findings instead of failing. `assertLayoutClean(checks, ignoredIds)`
and `layoutIssues(checks, ignoredIds)` run only the named checks, all of them for an empty list,
and skip the listed widget ids together with their children.

`withLayoutChecksOnScreenshot(checks...)` on the builder checks the layout with every captured
`saveScreenshot` and appends findings to `layout-issues.txt` in the screenshot directory, without
failing the test. Without arguments it runs all checks. A screenshot saved from an existing
`Screenshot` or by `saveItemRender` is not checked.

Next: [Render Settings and Input](Render-Settings-and-Input).
