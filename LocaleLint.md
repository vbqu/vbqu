# LocaleLint

**Compare nested locale JSON files for missing keys and placeholder mismatches.**

[Download ZIP](https://github.com/vbqu/vbqu/raw/refs/heads/main/LocaleLint.zip) · by [vbqu](https://github.com/vbqu) · MIT

![LocaleLint with the built-in example](LocaleLint.png)

[View HTML source](https://github.com/vbqu/vbqu/blob/main/LocaleLint.html) · Tests and license included in ZIP

## Start here

Extract the entire ZIP and open **index.html** in a recent Chromium browser. The example is editable. Reset restores the demo and discards current edits.

Paste a reference and its translation. The exported JSON report contains paths, issue types and expected or actual types and placeholders.

Paths use JSON Pointer escaping. Arrays compare by index. Placeholder checks compare simple named tokens such as `{name}`, including repeated tokens, in any order. ICU plural rules and translation quality are outside scope. Empty containers are tracked as entries. Inputs allow up to 64 levels and 300,000 code units each.

Use **Download** to save `locale-report.json`. The example and your edits stay on your device.

## Optional Windows setup

Run **Install.cmd** after extracting. This copies the app into `%LOCALAPPDATA%\Programs\LocaleLint` and adds **LocaleLint.cmd** to the Start menu. Remove that folder and the launcher under `%APPDATA%\Microsoft\Windows\Start Menu\Programs` to uninstall. The installer has not been tested on Windows.

## Development

Edit **index.html** directly. No build step, network requests or accounts. Project code is MIT.

Run the offline Chromium checks with Python 3.10+.

```sh
python -m pip install playwright pillow
python -m playwright install chromium
python test.py
```

Set `SCREENSHOT=1` to regenerate the README preview or `CHROMIUM` to select an installed executable.
