# zxoxz

Release hub for **zxoxz**, a build of [larp](https://git.larpcity.xyz/larpcity/larp) with frame-time fixes. Builds are published on the **Releases** page; the launcher's update check reads them from there. This repository holds no game files.

**Latest release:** none published yet.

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
GPL-3.0 ([LICENSE](LICENSE)). The source of each released build is inside its package (`source\`).
