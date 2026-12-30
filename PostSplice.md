# PostSplice

**Split long announcements into copyable messages without losing any text.**

[Download ZIP](https://github.com/vbqu/vbqu/raw/refs/heads/main/PostSplice.zip) · by [vbqu](https://github.com/vbqu) · MIT

![PostSplice with the built-in example](PostSplice.png)

[View HTML source](https://github.com/vbqu/vbqu/blob/main/PostSplice.html) · Tests and license included in ZIP

## Start here

Extract the entire ZIP and open **index.html** in a recent Chromium browser. The example is editable. Reset restores the demo and discards current edits.

Pick a budget for your destination. Use the individual copy buttons to send one part at a time. Nothing posts automatically.

Counting uses UTF-16 code units. The splitter respects grapheme clusters, then prefers your selected break type before falling back to words or hard wraps. Formatting syntax, code fences and links can cross message boundaries. Review each part. The downloaded text includes separators outside the per-message budget. Maximum 500 parts.

Use **Download** to save `messages.txt`. The example and your edits stay on your device.

## Optional Windows setup

Run **Install.cmd** after extracting. This copies the app into `%LOCALAPPDATA%\Programs\PostSplice` and adds **PostSplice.cmd** to the Start menu. Remove that folder and the launcher under `%APPDATA%\Microsoft\Windows\Start Menu\Programs` to uninstall. The installer has not been tested on Windows.

## Development

Edit **index.html** directly. No build step, network requests or accounts. Project code is MIT.

Run the offline Chromium checks with Python 3.10+.

```sh
python -m pip install playwright pillow
python -m playwright install chromium
python test.py
```

Set `SCREENSHOT=1` to regenerate the README preview or `CHROMIUM` to select an installed executable.
