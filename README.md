# Kodi SVT Play Addon

[![Python test suite](https://github.com/kodi-svtplay/xbmc-svtplay/actions/workflows/python-package.yml/badge.svg)](https://github.com/kodi-svtplay/xbmc-svtplay/actions/workflows/python-package.yml)

---

**About this fork:**

Uses [InputStream-Adaptive](https://kodi.wiki/view/Add-on:InputStream_Adaptive)
for maximum compatibility when playing streams. Otherwise playback may only work
for the first segment and stop after a few seconds.

Tested in Kodi 21 (Omega) in an Amlogic S905X4-K box.

---

With this addon you can stream content from SVT Play (svtplay.se).

The plugin fetches the video URL from the SVT Play website and feeds it to the Kodi video player.

It requires 19 (Matrix) to function.

## Development

Code is only being tested in Python 3.

### Running tests
The module responsible for parsing the SVT Play website has a couple of tests that can be run to verify its functionality.

To run these tests, execute the following commands from this repository's root folder:
```
python -m unittest discover -s tests/ -p test*.py
```
