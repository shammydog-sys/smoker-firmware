# smoker-firmware (public)

GitHub Pages site serving the **generic** Smoker Controller firmware and the ESPHome-style update manifest.

- Manifest: `https://shammydog-sys.github.io/smoker-firmware/manifest.json`
- The board's `update: platform: http_request` reads `manifest.json` once per power-on; `ota.path` is relative to the manifest.
- `version` must differ from the board's `esphome.project.version` for "Update available" to show (string compare, not semver).

**Never put personal Wi-Fi credentials, Home Assistant keys, or Doug's own-key builds here.** Source lives in the private `smoker-controller` repo.

## Publishing a new build
1. Bump `esphome.project.version` in the private repo, compile with `secrets-generic.yaml`.
2. Copy `firmware.ota.bin` / `firmware.factory.bin` into `firmware/` with the new version in the name.
3. Update `manifest.json`: `version`, `ota.path`, `ota.md5` (required — the board verifies it before switching), `ota.sha256`, `parts[0].path`.
4. Commit + push to `main`; Pages redeploys in about a minute.
