# ChapterCut

**Retime chapter lists after adding an intro or trimming the start of a video.**

[Download ZIP](https://github.com/vbqu/vbqu/raw/refs/heads/main/ChapterCut.zip) · by [vbqu](https://github.com/vbqu) · MIT

![ChapterCut with the built-in example](ChapterCut.png)

[View HTML source](https://github.com/vbqu/vbqu/blob/main/ChapterCut.html) · Tests and license included in ZIP

## Start here

Extract the entire ZIP and open **index.html** in a recent Chromium browser. The example is editable. Reset restores the demo and discards current edits.

Use MM:SS or HH:MM:SS followed by a title on each line. Start at zero and use increasing timestamps.

The chapter active at the cut becomes the first surviving chapter. A positive intro inserts a new chapter at zero. A cut beyond the last marker keeps that marker's title because the tool does not know the video duration. Verify against the final edit before publishing. The preview lists up to 30 chapters and the export contains all entries.

Use **Download** to save `chapters.txt`. The example and your edits stay on your device.

## Optional Windows setup

Run **Install.cmd** after extracting. This copies the app into `%LOCALAPPDATA%\Programs\ChapterCut` and adds **ChapterCut.cmd** to the Start menu. Remove that folder and the launcher under `%APPDATA%\Microsoft\Windows\Start Menu\Programs` to uninstall. The installer has not been tested on Windows.

## Development

Edit **index.html** directly. No build step, network requests or accounts. Project code is MIT.

Run the offline Chromium checks with Python 3.10+.

```sh
python -m pip install playwright pillow
python -m playwright install chromium
python test.py
```

Set `SCREENSHOT=1` to regenerate the README preview or `CHROMIUM` to select an installed executable.
