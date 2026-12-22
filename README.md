# 3DO Storage Manager

<img width="165" align="right" src="disc.png">A patch to force English on the 3DO's "Storage Manager" (メモリー管理) disc, version 2.1. The original disc already includes English, but switches to Japanese when used on a Japanese console.

The purpose of this patch is to give English speakers a convenient disc image for managing their 3DO save data, no matter which console they own. It can be used with an ODE that doesn't have a built-in storage manager (e.g., MNEMO's ODEs), or burned to a CD-R.

The original disc came with Panasonic's FZ-EM256 memory expansion unit. It's particularly useful for FZ-1 owners, as that console has no built-in way to manage saves. Some later models, like the FZ-10, do have one, but it can only delete them.

Download [3DO Storage Manager v2.1 (T-En v1.0).xdelta](https://github.com/DerekPascarella/StorageManager-EnglishPatch3DO/releases/download/1.0/3DO.Storage.Manager.v2.1.T-En.v1.0.xdelta) for use with [Delta Patcher](https://www.romhacking.net/utilities/704/) (or equivalent tools).

## Patching Instructions

<img align="right" width="250" src="https://i.imgur.com/r4b04e7.png">The XDelta patch file shipped with this release can be used with any number of Delta utilities, such as [Delta Patcher](https://www.romhacking.net/utilities/704/). It targets the [TOSEC disc image](https://data.spludlow.co.uk/tosec/tosec-iso/3DO%203DO%20Interactive%20Multiplayer%20-%20Applications%20-%20%5BISO%5D/3DO%20Storage%20Manager%20v2.1%20%281994%29%283DO%20Company%29%28JP%29%28en%29). Ensure the source ISO has an MD5 checksum of `703A03DE69E96933DEF7249E69EC2CE4`.

1. Click the settings icon (appears as a gear) and enable **Backup original file** and **Checksum validation**.
2. Click the "Original file" browse icon and select the unmodified ISO.
3. Click the "XDelta patch" browse icon and select the XDelta patch.
4. Click "Apply patch" to generate the patched ISO in the same folder containing the original ISO.
5. Verify that the patched ISO has an MD5 checksum of `EC8BBCBEF4B2A676EF27648A50D813A5`.

## Release Changelog

- **Version 1.0 (2026-12-21)**
  - Initial release.

## What's Changed

- English is now forced on every console. The original disc checks for the Japanese font built into Japanese consoles, and switches to Japanese if it's found.
- The save comment bar and credits screen, both missing when the original disc runs in Japanese, are now always available.
- Save comments written in Japanese no longer appear as garbled text. The game's title is shown instead if the disc recognizes the save, or "No comment available." if it doesn't.
- Fixed the comment bar showing the wrong save's comment after exchanging two saves or using Remove All.

<p align="center"><img width="400" src="screenshot_saves.png"> <img width="400" src="screenshot_help.png"></p>
