# For Developers

Nexus '28 is an **Electron** app (`main.js` + windows in `renderer/`), a small Swift helper for the Mac (`native/`), web apps on GitHub Pages (`docs/`), and **Supabase** for accounts, sync and the free key.

## The repo

| Folder | What's in it |
|---|---|
| `main.js`, `preload.js` | The main process and the bridge to the windows |
| `src/` | Everything that doesn't need a window: agents, providers, voice, study, missions, the Command Center's data, the brief… |
| `renderer/` | The windows: chat (`index.html`/`hud.js`), Quick Ask, Quick Chat, Command Center, Settings, the orb |
| `native/` | `NexusCore.swift` (speech, wake word, calendar, OCR), `Brightness.swift`, `Thermal.swift` |
| `docs/` | GitHub Pages: `companion/` (N28C), `try/` (Test Run), `news/` (Apoji News), `guide/`, `whats-new/` |
| `supabase/` | One SQL file per release (`nexus-vX.Y.Z.sql`) and the Edge Functions |
| `test/` | Unit tests (`vNNN.test.js`) and Electron smoke tests (`*-smoke.js`) |

## Run it

```
npm install
npm run build:helper     # Mac only: the Swift helper (speech, wake word, calendar)
npm start
```

## Test it

```
npm test                 # every unit test (fast)
npm run smokes           # the real app with a fake helper and mock servers (Linux: xvfb-run -a npm run smokes)
npm run smoke:command    # just one of them
```

Every push runs the tests on Mac, Windows and Linux (`.github/workflows/tests.yml`).

## Shared files

Some files are shared between the app, N28C, Test Run and Apoji Admin. Edit the original in `renderer/`, then:

```
npm run sync:companion   # copies orb.js, widgets.js, cosmetics.js… into docs/companion
```

## Make a release

1. Bump `version` in `package.json` and add an entry at the top of `docs/whats-new/changes.json`.
2. `node scripts/build-feed.js` (the RSS feed) and `npm test`.
3. Run the release's SQL file in the Supabase SQL editor if there is one.
4. Commit, push, then tag:
   ```
   git tag vX.Y.Z && git push origin vX.Y.Z
   ```
   The tag runs `.github/workflows/release.yml`: it builds the Mac `.dmg`/`.zip` and the Windows installer and publishes the GitHub release that the in-app updater reads. Tags with a dash (`v4.9.0-beta.1`) are betas.
5. If GitHub doesn't start the release, push the tag again:
   ```
   git push origin :refs/tags/vX.Y.Z && git push origin vX.Y.Z
   ```
6. Update this wiki: `npm run wiki`, then push the wiki repo (below).

## Update the wiki

This wiki is made by `scripts/build-wiki.js` from the in-app guide, the changelog and the settings defaults.

```
git clone https://github.com/apojidelegraphics/Nexus-28.wiki.git ../Nexus-28.wiki   # once
npm run wiki
cd ../Nexus-28.wiki && git add -A && git commit -m "Wiki for vX.Y.Z" && git push
```

## Embed Nexus on a site

**Settings → Developers** makes a snippet for a chat box or button on your own site. See [DEVELOPERS.md](https://github.com/apojidelegraphics/Nexus-28/blob/main/docs/DEVELOPERS.md).

---
<sub>Nexus '28 4.8.4 · Apoji Delegraphics · This page is made from the app itself and updated with every release.</sub>
