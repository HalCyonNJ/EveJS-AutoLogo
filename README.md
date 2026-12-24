# autoLogo

EveJS **261223.2** server-side mod for native Windows and Docker. Drop a PNG or JPEG named after an entity id into one folder to serve custom **image-service** logos: ship emblems and alliance logos in the UI.

**Version:** `261223.2.0` (aligned with EveJS `261223.2`, the only supported server version).

> **Scope:** autoLogo does **not** change the ordinary corporation logo drawn in the game UI. The EVE client's `CorpIcon` composes that locally from the corporation's shape and colour fields and never requests an image for it. No client patch is shipped.

## Use

```
_local/autoLogo/logo/99000001.png     alliance
_local/autoLogo/logo/98000001.jpg     corporation image-service logo
```

- PNG or JPEG, max 1280x1280; rendered into the square sizes 32, 64, 128, 256, 512, 1024.
- Default folder `_local/autoLogo/logo` (outside the mod package). Set `logoPath` in `config/autoLogo.json` to move it. The legacy `mods/autoLogo/logo` is used when `logoPath` is absent.
- Add, overwrite or delete `<id>.png|jpg|jpeg`; the folder is watched and re-checked every minute. There are no commands.
- If a replaced image does not show, clear the EVE client image cache (`%LOCALAPPDATA%\CCP\EVE\...`); the client caches textures.

## Install / uninstall

```powershell
node installer/install.js --server "<EveJS root>"
node installer/install.js --server "<EveJS root>" --docker-only
docker compose build init
docker compose up -d --no-deps server
```

The Docker installer adds the `./mods/autoLogo/logo:/app/mods/autoLogo/logo` bind mount. Uninstall with `node installer/uninstall.js --server "<EveJS root>"` (keeps `logo/`; add `--purge-logos` to remove it) and rebuild.

Startup log: `[autoLogo] v261223.2.0 active - <logo folder> -> <published folder>`. The mod only removes ids it published itself; unreadable or badly named files are ignored and logged once.

## Docs

- [HOW-IT-WORKS.md](HOW-IT-WORKS.md) - image pipeline, resolver wrapper and invariants for agents/maintainers
- [CHANGELOG.md](CHANGELOG.md) - current release only
- Releases: <https://github.com/HalCyonNJ/EveJS-AutoLogo/releases>

## Discord release post

```text
🎨 autoLogo 261223.2.0 — for EveJS 261223.2
Custom logos for ship emblems, alliance UI logos and image-service corporation logos.
Drop <id>.png/.jpg into _local/autoLogo/logo — hot-reloaded, no commands.
Note: the corporation logo in the in-game UI is drawn by the client and is not changed.
• native Windows + Docker, server-side only, no client patch
https://github.com/HalCyonNJ/EveJS-AutoLogo/releases/tag/v261223.2.0
```
