# ReleaseNest

**Group Conventional Commit subjects into an editable Markdown changelog.**

[Download ZIP](https://github.com/vbqu/vbqu/raw/refs/heads/main/ReleaseNest.zip) · by [vbqu](https://github.com/vbqu) · MIT

![ReleaseNest with the built-in example](ReleaseNest.png)

[View HTML source](https://github.com/vbqu/vbqu/blob/main/ReleaseNest.html) · Tests and license included in ZIP

## Start here

Extract the entire ZIP and open **index.html** in a recent Chromium browser. The example is editable. Reset restores the demo and discards current edits.

Edit the generated Markdown before saving. Changing any input regenerates it and replaces manual edits.

Paste one subject per line from a command such as `git log -30 --pretty=format:%s`. Short hashes are optional. An exclamation mark before the colon takes priority over category filters. Unrecognized formats go into Other. The parser reads subjects only, so body footers are ignored. Markdown inside subjects stays active. Review content before publishing.

Use **Download** to save `CHANGELOG.md`. The example and your edits stay on your device.

## Optional Windows setup

Run **Install.cmd** after extracting. This copies the app into `%LOCALAPPDATA%\Programs\ReleaseNest` and adds **ReleaseNest.cmd** to the Start menu. Remove that folder and the launcher under `%APPDATA%\Microsoft\Windows\Start Menu\Programs` to uninstall. The installer has not been tested on Windows.

## Development

Edit **index.html** directly. No build step, network requests or accounts. Project code is MIT.

Run the offline Chromium checks with Python 3.10+.

```sh
python -m pip install playwright pillow
python -m playwright install chromium
python test.py
```

Set `SCREENSHOT=1` to regenerate the README preview or `CHROMIUM` to select an installed executable.
