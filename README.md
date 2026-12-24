# autoLogo

One mod for both customisable entity logos: **alliances** and **corporations**.
Drop an image named after the entity id into one folder - alliance ids and
corporation ids never collide, so a single folder serves both.

**Scope:** autoLogo customises the **image-service** logos — ship emblems that fetch `/Corporation/<id>_<size>.png`, and alliance logos in the UI (`/Alliance/<id>_<size>.png`). It does **not** change the ordinary corporation logo drawn in the game UI: the EVE client's `CorpIcon` composes that locally from the corporation's shape and colour fields and never requests an image for it. No client patch is shipped.

```
_local/autoLogo/logo/99000001.png     (alliance)
_local/autoLogo/logo/98000001.jpg     (corporation)
_local/autoLogo/logo/98000002.jpeg
```

The folder defaults to `_local/autoLogo/logo`, **outside the mod package**, so a
launcher update cannot replace it. `config/autoLogo.json` with
`{"logoPath": "<folder>"}` (relative to the EveJS root) overrides the location;
an existing `mods/autoLogo/logo/` from an older install is still honoured when
the setting is absent.

* PNG or JPEG, up to **1280 x 1280**; larger images are scaled down to fit.
* Every source is rendered into the six square sizes the image service asks for
  (32, 64, 128, 256, 512, 1024), aspect preserved, transparent padding.
* Alliance files go through the vendor's own `allianceImageStore`; corporation
  files are served by wrapping the image edge's resolver in memory. **No EveJS
  source file is edited.**
* The folder is watched (about a second) and re-checked every minute.
* The image service sends `Cache-Control: public, max-age=300`, but the EVE
  client also keeps its own texture cache and may keep an old logo much longer.
  If a replaced logo does not show up, clear the client image cache
  (`%LOCALAPPDATA%\CCP\EVE\...`) or use a fresh client; that is a client cache
  issue, not a server one.

## Install

```powershell
node installer/install.js --server "D:\path\to\EveJS"
node installer/install.js --server "D:\path\to\EveJS" --docker-only
node installer/install.js --status --server "D:\path\to\EveJS"
```

The installer registers the preload (Docker entrypoint and/or `StartServer.bat`),
keeps `mods/` in the `.dockerignore` allowlist and adds the legacy logo bind mount:

```yaml
- ./mods/autoLogo/logo:/app/mods/autoLogo/logo
```

Then rebuild once on Docker:

```bash
docker compose build init
docker compose up -d --no-deps server
```

`installer\uninstall.js` reverses the registration and keeps `logo/` unless
`--purge-logos` is given. Details: [installer/README.md](installer/README.md).

## Changing a logo

There are no commands; the folder is the whole interface:

| Action | Result |
|---|---|
| drop `<id>.png|jpg|jpeg` | published to both paths within about a second |
| overwrite the file | new bytes are published (hash change detected) |
| delete or rename the file | both published copies are removed |

The mod keeps its own small state file (`corporation-logo/.autoLogo-state.json`) so
"source removed" also removes the published files after a restart; it only ever
touches ids it published itself. Ignored files (wrong name, not a real image) are
logged once per sweep.
## How it works

The game server process renders and publishes; the image edge runs in a child
process forked from the game server and inherits this mod's preload, so it wraps
`resolveImageRequest` in memory. A request for a corporation with a published
file is answered from that file, and everything else falls through to the vendor
resolver. Alliance logos use the vendor's existing file-backed store.

## Boot line

```
[autoLogo] v261223.2.0 active - <logo folder> -> <published folder>

```

## Tests

```
node test/run.js
```
