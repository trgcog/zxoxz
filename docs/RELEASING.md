# Releasing (for the maintainer)
Needs the private signing key, kept offline and never in this repository.

1. Build the share package zip (`tools/larpshare.py`).
2. `python -I tools/larprelease.py manifest --package <zip> --version X.Y --exe-sha256 <hex> --translator <key> --url https://github.com/trgcog/zxoxz/releases/download/vX.Y/<zip name> --notes-url <release page> --precompile yes|no [--older <previous manifest.json>] --out manifest.json`
   - a rare patch: add `--patch-package <patch zip> --patch-url <url> --patch-from <version>` (repeat for each version it applies to) and `--precompile no`. A patch is refused if a precompile would follow.
3. `python -I tools/larprelease.py sign --manifest manifest.json --key <private.pem>` writes `manifest.sig`.
4. `python -I tools/larprelease.py verify --manifest manifest.json --pub <public.xy>`.
   - **Before publishing, look at what the launcher shows:** `tools/release_check.ps1 -Version X.Y.Z -Patch <patch zip>` (the launcher as a player has it after the update) must end with 0 faults. Version numbers are read from `zxoxz-version.txt`, never written into the launcher.
5. Create the release `vX.Y` with the zip(s), `manifest.json` and `manifest.sig`. The launcher reads `https://github.com/trgcog/zxoxz/releases/latest/download/manifest.json`, so the newest non-pre-release is what players see. **A patch** is +0.0.1 (v8.0 to v8.0.1) and holds only the patch zip, `manifest.json` and `manifest.sig`; its manifest names the last full package, and its notes and the README link that package directly, because "latest" then shows no full download.
6. **Keep the repository current, in the same task:** `gh repo edit trgcog/zxoxz --description "zxoxz vX.Y: <what it is>, a build of larp with frame-time fixes"`; set the README's "Latest release" line to vX.Y; check `PUBLIC_KEY.txt` still matches the key pinned in the launcher's `tools/zxupdate.ps1`; push. A release with a stale description or README is not finished.
