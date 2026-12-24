# Changelog

## 1.1.7 - 2026-12-24

**Compatibility only: re-checked against EveJS 261223.2.**

- All six server files the mod touches are identical in content between
  261130.2 and 261223.2. The upstream release only converted four of them from
  CRLF to LF (`allianceImageStore.js`, `_secondary/image/imageRequestResolver.js`,
  `services/_shared/orderedProcessClient.js`, `gameStore/storeRoot.js`);
  `edge/image/imageEdgeRuntime.js` and `edge/image/imageEdgeProcess.worker.js`
  are byte-identical. The in-memory resolver wrapper, the alliance store calls
  and the image-edge fork inheritance therefore work unchanged; the suite is
  14/14 and already-published logos stay untouched.
- `compatibility.evejsVersions` now also lists `261223.2`.
- No code change, no server source edit.

## 1.1.6 - 2026-12-02

**Compatibility only: re-checked against EveJS 261130.2.**

- Every server file the mod touches is byte-identical between 261126.2 and
  261130.2: `allianceImageStore.js`, `_secondary/image/imageRequestResolver.js`,
  `edge/image/imageEdgeRuntime.js`, `edge/image/imageEdgeProcess.worker.js`,
  `services/_shared/orderedProcessClient.js` and `gameStore/storeRoot.js` (same
  SHA-256), so the in-memory resolver wrapper, the image-edge fork inheritance
  and the alliance store calls work unchanged.
- The alliance and corporation files published under 261126.2 are still served
  unchanged; the suite is 14/14.
- `compatibility.evejsVersions` now also lists `261130.2`.
- No code change, no server source edit.

## 1.1.5 - 2026-11-29

**Compatibility only: re-checked against EveJS 261126.2.**

- Every server file the mod touches still has the shape it relies on in
  261126.2: `allianceImageStore.js` (`storeAllianceLogo`,
  `listAllianceLogoPaths`), `_secondary/image/imageRequestResolver.js` (still a
  synchronous `resolveImageRequest`), `edge/image/imageEdgeRuntime.js` and
  `edge/image/imageEdgeProcess.worker.js` (the worker still receives the server
  preload through `fork`'s inherited execArgv, and still destructures the
  resolver after it), and `services/_shared/orderedProcessClient.js`.
- The alliance and corporation files published under 261115.2 are still served
  unchanged; the suite is 14/14.
- `compatibility.evejsVersions` now also lists `261126.2`.
- No code change, no server source edit.

## 1.1.4 - 2026-11-17

**Third-party launcher support: update-safe logo folder and GitHub updates.**

- The logo folder now defaults to `_local/autoLogo/logo`, outside the mod
  package, so a launcher update (which replaces the whole package directory)
  cannot delete the images. `config/autoLogo.json` (`logoPath`, relative to the
  EveJS root) overrides it; an existing `mods/autoLogo/logo/` is still used when
  no setting exists, so upgrades from 1.1.3 behave exactly as before.
- Added the schema-3 `settings` declaration (`logoPath`, string, default
  `_local/autoLogo/logo`) and the `updates` block (`HalCyonNJ/EveJS-AutoLogo`,
  asset `autoLogo-{version}.zip`, `tagPrefix: v`).
- No other behaviour change.

## 1.1.3 - 2026-11-16

**Compatibility only: re-checked against EveJS 261115.2.**

- Every server file the mod touches is byte-identical in 261115.2:
  `allianceImageStore.js`, `services/_shared/orderedProcessClient.js`,
  `_secondary/image/imageRequestResolver.js`, `edge/image/imageEdgeRuntime.js`
  and `edge/image/imageEdgeProcess.worker.js` (same SHA-256 as 261108.1), so the
  in-memory resolver wrapper and the fork inheritance still work unchanged.
- `compatibility.evejsVersions` now also lists `261115.2`.
- No code change, no server source edit.

## 1.1.2 - 2026-11-09

**Compatibility only: re-checked against EveJS 261108.1.**

- Every server file the mod touches is byte-identical in 261108.1:
  `allianceImageStore.js`, `services/_shared/orderedProcessClient.js`,
  `_secondary/image/imageRequestResolver.js`, `edge/image/imageEdgeRuntime.js`
  and `edge/image/imageEdgeProcess.worker.js`, so the in-memory resolver wrapper
  and the fork inheritance still work unchanged.
- `compatibility.evejsVersions` now lists `261018.1`, `261028.1` and `261108.1`.
- No code change, no server source edit.

## 1.1.1 - 2026-10-29

**Compatibility only: re-checked against EveJS 261028.1.**

- Every server file the mod touches is byte-identical in 261028.1:
  `allianceImageStore.js`, `_secondary/image/imageRequestResolver.js`,
  `edge/image/imageEdgeRuntime.js`, `edge/image/imageEdgeProcess.worker.js` and
  `_shared/orderedProcessClient.js`, so the in-memory resolver wrapper and the
  fork inheritance still work unchanged.
- `compatibility.evejsVersions` now lists `261018.1` and `261028.1`.
- No code change, no server source edit.
## 1.1.0 - 2026-10-21

First release, for EveJS 261018.1 (Docker and native loader paths).

- One folder for both image kinds: `logo/<id>.png|jpg|jpeg`, because alliance ids
  and corporation ids never collide.
- Every source is rendered into the six square sizes (32 … 1024) with the aspect
  ratio preserved and transparent padding; images above 1280 x 1280 are scaled
  down first.
- Alliance logos are published through the vendor's `allianceImageStore`;
  corporation logos are served by wrapping the image edge's
  `resolveImageRequest` in memory, so no EveJS source file is edited.
- No command layer: the folder is the interface (add/overwrite to publish, delete
  or rename to remove). A state file makes removal survive restarts and keeps the
  mod from touching files it did not publish.
- Ignored files are recorded during every scan and the next command lists them
  (wrong name, not a real image, id that is neither an alliance nor a
  corporation).
- Documented that the EVE client texture cache can keep an old logo after the
  five-minute HTTP window; clearing the client image cache is the reliable fix.
- Installer registers the preload in both deployment kinds, keeps `mods/` in the
  Docker build context and adds the logo bind mount; uninstall keeps `logo/`
  unless `--purge-logos` is given.
