# Changelog

autoLogo for EveJS 261223.2. Only the current release is documented here; older releases remain available on the repository's GitHub Releases page.

## 261223.2.0 - 2026-12-24

**EveJS 261223.2 release, version aligned with the EveJS version.**

- The mod's version is now `261223.2.0` for EveJS 261223.2. `compatibility.evejsVersions` lists only `261223.2`; install older server versions with the previous releases on GitHub.
- All six server files the mod touches are identical in content to the previous reviewed tree. The upstream release only converted four of them from CRLF to LF (`allianceImageStore.js`, `_secondary/image/imageRequestResolver.js`, `services/_shared/orderedProcessClient.js`, `gameStore/storeRoot.js`); `edge/image/imageEdgeRuntime.js` and `edge/image/imageEdgeProcess.worker.js` are byte-identical. The suite is 14/14.
- In-game test passed on the live 261223.2 server (operator confirmed, 2026-12-24): custom images show on ship emblems and alliance UI logos.
- **Scope:** this is a server-side mod. The ordinary corporation logo in the game UI is composed locally by the client's `CorpIcon` from the corporation's shape/colour fields and is not changed by autoLogo. There is no client patch.
- Docs: README simplified to the short user guide + Discord release post; HOW-IT-WORKS stays the detailed agent/maintainer reference; MANUAL, installer README and logo README retired.
- No server source edit.
