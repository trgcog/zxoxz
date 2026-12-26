# zxoxz

Release hub for **zxoxz**, a build of [larp](https://git.larpcity.xyz/larpcity/larp) with frame-time fixes. Builds are published on the **Releases** page; the launcher's update check reads them from there. This repository holds no game files.

**Latest version:** v8.2.0 (2026-12-26), fixes for texture loading, frame generation, DLSS, ray tracing, mouse and controller, many after VODKA 0.9.2. **Built and reviewed, not tested in the game yet:** the update menu or `rollback.bat` takes you back. No new precompile. It includes v8.1.6: back to the mods of v8.1.0 (Kerosene 0.12.1-alpha, VISE 0.8.0, Custom Radio 1.9.1), because the newer ones of v8.1.5 can make the game stutter; the build itself is v8.1.0's. No new precompile. It includes v8.1.0, the CoinTosser update: the game, the processor and the graphics card work together with less effort, and four new settings trade a little of the picture for speed. No new precompile. It includes v8.0.9.5: the graphics driver's background shader work now stays on two processor threads ("Driver background" is `pin` by default), so it takes less from the game when the processor is the limit; measured on one PC only. It includes v8.0.9.4: an attempt to fix the black world on cards without ray tracing (tested outside the game only, not on such a card yet). It includes v8.0.9.3: it should now start on GTX 10 and 16, Radeon RX 400, 500, Vega and RX 5000, and Intel Arc A (not yet tried on any of these cards; logs are welcome), and what your card cannot use is grey and says why. It includes v8.0.9.2: loadouts apply and save properly. It includes v8.0.9.1: achievements on Home and a new page layout. It includes v8.0.9: XeSS frame generation (new, not yet tried in play by us), a new downloads page, colour themes, a live list of what uses your card, a hitch timeline and disk clean-up. It includes v8.0.8 (the Custom radio and Kerosene mods come with their files), v8.0.7 (DLSS frame generation turned on in F10 while you play starts at once, also with the Streamline pacer), v8.0.6 (every saved loadout shows in the list again), v8.0.5 (updates run in the launcher's own window and can be rolled back), v8.0.4 (the launcher shows the version you really have), v8.0.3 (less needless work for the processor, and every core in use on Intel processors that mix fast and slow ones), v8.0.2 (better graphics card use where the processor sets the speed, 1080p for example) and v8.0.1 (the launcher looks for updates each time it opens). v8.0 itself: a new shader translator, less work and less card memory per frame, new F9 and F10 screens, a redesigned launcher, and picture features such as HDR tone mapping and varied weather. On my RTX 4060 8 GB at 1440p native it runs at about 27 fps where v7.2 ran at 19 (standing at one spot). It needs a precompile of 15 to 20 minutes.

**Latest release:** [v8.2.0](https://github.com/trgcog/zxoxz/releases/latest). New here: download the full package, [`zxoxz-v80-share.zip`](https://github.com/trgcog/zxoxz/releases/download/v8.0/zxoxz-v80-share.zip), then press **U** in its launcher to get v8.2.0. Already on v8.0 to v8.1.6: press **U**. No new precompile.

## What each release holds
| File | What it is |
|---|---|
| `zxoxz-vNN-share.zip` | the whole package: unpack it into your game folder, as the README inside says |
| `manifest.json` | version, size, SHA-256 of the package and exe, whether a precompile follows |
| `manifest.sig` | the manifest's signature (ECDSA P-256), checked by the launcher against the key in `PUBLIC_KEY.txt` |
| `zxoxz-vNN-patch.zip` | only on a **rare patch release**: just the changed files, for the version(s) the manifest names |

Every release carries the full package, so a patch release is never required: the launcher takes the patch when your version is listed in it, otherwise the full package.

## Releases
- **Full release** (7.3 to 7.4): unpacks beside your old version; your save, settings and loadouts are copied over on the first start; the old version stays for rollback. A changed shader translator means a precompile afterwards, and the launcher says so before you download.
- **Patch release** (7.3 to 7.3.1, rare): only when the shader translator is unchanged, so the precompile holds. Files are swapped in place and the previous ones kept for **Undo the last update**.

## Trust
The launcher installs nothing whose signature or SHA-256 does not match. The signing key's public half is in [PUBLIC_KEY.txt](PUBLIC_KEY.txt) (64 bytes as hex, x then y, ECDSA P-256). The update check sends no identifier and no query; it can be turned off on the launcher's Tools page. If this key ever changes, the new one is announced with a new full release, never by an update the old key did not sign.

## Licence
GPL-3.0 ([LICENSE](LICENSE)). The source of each released build is inside its package (`source\`); a patch that changes the program brings the changed source files with it.
