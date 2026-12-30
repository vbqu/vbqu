<img align="right" width="116" alt="Ember, an eight-frame loop made with SheetLoop" src="https://raw.githubusercontent.com/vbqu/SheetLoop/main/Ember.gif">

# vbqu

I build tools for the little jobs between writing code and shipping a project. Most run in a single browser tab and work offline.

The bouncing sprite is Ember. You can change its timing in [SheetLoop](https://github.com/vbqu/SheetLoop).

## Pick a tool

| I want to… | Project | Get it |
| --- | --- | --- |
| Review AI edits before they touch my files | [ForgeDesk](https://github.com/vbqu/ForgeDesk) | [Windows x64](https://github.com/vbqu/ForgeDesk/releases/tag/v0.1.0) |
| Turn inline diff notes into a Markdown checklist | [PatchBrief](https://github.com/vbqu/PatchBrief) | [ZIP](https://github.com/vbqu/PatchBrief/archive/refs/heads/main.zip) |
| Catch missing images and wrong filename casing | [DocPathCheck](https://github.com/vbqu/DocPathCheck) | [Python CLI](https://github.com/vbqu/DocPathCheck#get-started) |
| Turn Git history into a spinning record | [DevReplay](https://github.com/vbqu/DevReplay) | [ZIP](https://github.com/vbqu/DevReplay/archive/refs/heads/main.zip) |
| Pick stills and make a timestamped video grid | [FrameAtlas](https://github.com/vbqu/FrameAtlas) | [ZIP](https://github.com/vbqu/FrameAtlas/archive/refs/heads/main.zip) |
| Fix subtitles that drift out of sync | [CueShift](https://github.com/vbqu/CueShift) | [ZIP](https://github.com/vbqu/CueShift/archive/refs/heads/main.zip) |
| Turn a sprite sheet into a transparent GIF | [SheetLoop](https://github.com/vbqu/SheetLoop) | [ZIP](https://github.com/vbqu/SheetLoop/archive/refs/heads/main.zip) |
| Fit a batch of images under an upload limit | [PixelCrate](https://github.com/vbqu/PixelCrate) | [ZIP](https://github.com/vbqu/PixelCrate/archive/refs/heads/main.zip) |
| Compare CSV exports even when rows move | [RowDelta](https://github.com/vbqu/RowDelta) | [ZIP](https://github.com/vbqu/RowDelta/archive/refs/heads/main.zip) |

For a browser tool, extract the ZIP and open **index.html**. DevReplay uses **DevReplay.html**. Each project includes its source and tests.

## A quick workflow for a video preview

1. Open a clip in **FrameAtlas**, pick a grid and replace any frames that landed on a cut.
2. Save the sheet as a PNG. Drop it into **PixelCrate** if the image is too large to share.
3. Put it in your README and run **DocPathCheck** to catch a misspelled image path.

[![FrameAtlas preview with nine selected shots](https://raw.githubusercontent.com/vbqu/FrameAtlas/main/preview.png)](https://github.com/vbqu/FrameAtlas)

Found a rough edge? Open an issue in the relevant project with the steps to reproduce it and a small sample you can share publicly.
