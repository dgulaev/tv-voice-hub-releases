# TV Voice Hub

Movie and TV hub for **Google TV** and **Android TV**.

Google voice **stays**. Voice Hub adds a dock on the movie card, its own screen with history and bookmarks, an **Aggregator** (library, catalog, and tracker shelves), plus voice and text search. Google apps are never uninstalled or disabled.

This repository hosts **public APKs** and [`version.json`](./version.json) for in-app update checks.

[Русский README](./README.md)

---

## Download

1. Open [Releases](https://github.com/dgulaev/tv-voice-hub-releases/releases) → download the `.apk` (e.g. `TV-Voice-Hub-0.1.33.apk`).
2. The current version is also listed in [`version.json`](./version.json).

This is a **release** build: not `debuggable`, with minify and a release signature.

Install via a file manager / browser on the TV, or from a PC:

```bash
adb install -r TV-Voice-Hub-….apk
```

Allow installs from unknown sources if the system asks.

---

## First-time setup

### 1. Developer mode

**Settings → About** → tap “Build” / “Android TV version” **OK 7 times**.

### 2. Debugging

**Settings → Developer options**: enable **USB debugging** (and **Wireless debugging** if available) → **Allow**.

### 3. In the app

**TV Voice Hub** → device setup → **Run setup**.

The dock indicator should turn green. On TCL / Xiaomi / Google TV, the Google mic stays on.

If the dock did not start: **Open accessibility** → enable **TV Voice Hub**.

Fallback: **Copy commands for PC** → `adb connect IP:port` → paste the commands into Terminal.

Rollback: **Restore Google settings** — the dock turns off; Google voice remains.

---

## How to use

### Dock on the Google card

1. Open a movie card in Google (search / suggestions).
2. **Google TV:** press **Up** on the top buttons to enter the dock; Up again to exit.
3. **Android TV** (Shield and boxes without Entity): dock on the search knowledge card, or on the screen with the apps row under YouTube. Optional: hide the dock with **Back** until the next search.
4. Chips open search / the title in an installed app; there is a **Torr** chip for torrents straight from the dock.

Mouse support in the dock and hub — toggle in dock settings.

### Hub (home screen)

History, bookmarks, catalog tabs (Kinopoisk, RuTracker, Kinozal, NNM-Club), **Xtream Codes** (Live / Movies / Series), **Aggregator**, sort, genre filter, and **Continue** from series progress.  
Title card: trailer, TMDB / Kinopoisk / IMDb ratings, cast, reviews, similar titles, “Watch in …”, tracker torrent chips.

Use the remote mic or open the app from the home screen — search by title (year optional), by actor, plus simple queries (weather, time, calculator, open an app).

### Xtream Codes

Enter server, username, and password for **Xtream Codes** in settings. The side menu then shows **Live TV**, **Movies**, and **Series** (right after Bookmarks).

1. **Live** — groups and channels, favorites, archive and LIVE badges from EPG.  
2. Open a channel in the **built-in hub player** (or an external IPTV player if selected in settings).  
3. **Movies / Series** — poster grids, favorites, Home search across all content kinds.  
4. Series detail: seasons and episodes, watch progress, catalog enrichment for posters and overviews.  
5. **EPG** — programme guide, archive (timeshift), day navigation; in the player — channels and EPG beside the picture.

Catalog data loads fast: local snapshot first, network refresh in the background.

### Built-in player

Media3 player for live, archive, Xtream movies/series, and torrents (including system “open video” intents).

- OSD: play/pause, seek step, progress and programme strip from EPG  
- Live: channel list and EPG side by side; hold ↑↓ keeps the list in sync  
- Movies/torrents: resume or start over; buffer percent; keep buffering while paused  
- Display refresh matching (Auto / seamless / manual); live defaults toward 50 Hz for typical 25/50 channels  
- Surround passthrough, VOD disk cache, tunneled video  
- Optional external IPTV player for Xtream (including Nova Video Player)

### Aggregator

One query in the side menu → shelves as they become ready:

- history and bookmarks;
- TMDB / Kinopoisk catalog;
- top torrents from **RuTracker**, **Kinozal**, **NNM-Club** (seeders, size, badges).

Open a title card or a torrent and send it to TorrServe. If sign-in or an access check is needed, the shelf shows status and a jump into the tracker section.

---

## Features

### Dock and devices

- Provider chips on the Google card; opacity, width, and size settings
- Google TV plus a separate Android TV branch (Shield, Amlogic, etc.) without breaking Entity
- Device-profile tips in setup; “quiet Home” on some Amlogic / Ugoos boxes
- Home screen row / channel (history or bookmarks)
- **Enable logs** mode for device reports (window dump, dock trace)
- Setup guide and help inside the app

### Aggregator and search

- Tracker shelves load **asynchronously** and do not wait for the TMDB/KP catalog
- Tracker cards: seeders and size, age, ★/FL badges, KP/IMDb hints, kind (movie / series / pack)
- Better title/poster matching (franchise year awareness)
- Hub keyboard: RU/EN, 123, voice, blinking caret
- **Settings → Aggregator**: ranking priority, match strictness, preferred size, cards per shelf, enable/disable trackers, reset defaults

### Trackers in the menu

- **RuTracker**, **Kinozal**, **NNM-Club** — side-menu sections (can be hidden in settings)
- Forum browse, search, favorites, mirrors, Refresh, load-more on scroll
- Account sign-in (NNM: site page with remote cursor + system keyboard); site access check when needed
- **Clear cookies** chip — only for the current tracker
- Kinozal: search presets and formulas
- From a torrent: **Play / Add & play / Add** in TorrServe; **Back** returns to the catalog or Aggregator

### Library and detail

- Search across history and bookmarks; library sort and bookmark genre filter
- Actor search: filmography grid with reliable focus return
- Single-row mode: backdrop, overview, ratings
- Remove from history via a button on the detail card (no accidental long-OK on the history grid)
- Tracker torrent chips on the title card
- UI language: Russian / English
- Focus and scroll motion (can be turned off under Appearance); mouse and touch drag-scroll on grids

### Bookmark sync

- CUB / Luno / Lift / NUM
- **Trakt** — code / QR sign-in, import and export
- **Kinopoisk** — QR sign-in, import “Watch later”, sidebar tab, KP rating on cards
- Hub backup export / import to device storage

### Xtream Codes (IPTV)

- Connect with URL / username / password; **Live**, **Movies**, **Series** in the menu
- Live channels: groups, favorites, icons, archive and LIVE marks
- EPG and programme archive (timeshift); scroll and focus without jumps
- VOD and series: categories, posters, favorites, title search
- Series detail with seasons/episodes and progress; poster and overview enrichment
- Fast entry: local catalog first, network refresh in the background
- Play in the built-in player or an external IPTV client

### Built-in player (Media3)

- Live, archive, Xtream VOD/episodes, torrents, and system VIEW intents
- Bottom bar: seek, progress, programme boundaries from EPG
- Side channel/EPG panel during live
- Resume / start-over dialog for VOD and torrents
- Buffer indicator for files; keep filling while paused; clear session cache on exit
- Refresh rate: Auto (match film frames), seamless, manual; live uses the 50 Hz family for 25/50
- Surround passthrough, tunneled video, VOD disk cache
- Seek step, OSD timeout, and on-screen clock settings

### Torrents and playback

- **Torr** chip in the dock; modal with seasons, search progress, parser name
- JacRed parser: auto mirrors, custom URL, sort, dedupe
- **TorrServe**: LAN discovery / custom address; download, share, delete; action chooser on the remote
- **TorrStream**, **Jellyfin**, and other providers in the dock and hub; return to the hub after Jellyfin
- “Watch in” list is configurable: on/off and order
- External IPTV players for Xtream (including Nova Video Player) if you prefer not to use the built-in one

### TMDB metadata

- Access modes in settings: auto / device DNS / DoH / custom proxy (TMDB only)
- Probe API and images from settings
- Metadata and posters via the app cloud proxy (+ fallback mirrors)

### Updates and support

- **Check for update** → **Download and install** (progress + system installer)
- Red badge on Settings when a new version is available
- About → contacts

---

## Updates

In settings: **Check for update**.

The app reads:

`https://raw.githubusercontent.com/dgulaev/tv-voice-hub-releases/main/version.json`

If `versionCode` is higher — download the APK from `apkUrl` or from [Releases](https://github.com/dgulaev/tv-voice-hub-releases/releases) and install over the current build (or use **Download and install** in the app).

---

## Notes

- We do not remove Google, kill the remote service, or force volume changes.
- Developer mode and debugging are needed at least once to grant dock permissions.
- Without a network, the metadata card may be thinner.
- The repo is public: the APK is available from the release link.

---

## Version mirror

| File / URL | Purpose |
|------------|---------|
| [`version.json`](./version.json) | `versionCode`, `versionName`, `apkUrl` |
| [Releases](https://github.com/dgulaev/tv-voice-hub-releases/releases) | `.apk` files |

```json
{
  "versionCode": 33,
  "versionName": "0.1.33",
  "apkUrl": "https://github.com/dgulaev/tv-voice-hub-releases/releases/download/v0.1.33/TV-Voice-Hub-0.1.33.apk"
}
```
