Back to [Design](Design)

Origin: request from Stefan (no ticket yet). Related: [#1687](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1687) (video archive), [#1447](https://github.com/stefanhendriks/Dune-II---The-Maker/issues/1447) (sound manager), PR [#1405](https://github.com/stefanhendriks/Dune-II---The-Maker/pull/1405) (Introduction button, `cVideoState`).

Status: **draft**. Scope is the code side only. Hosting is Stefan's job. Analysed against master `a51b97f1`.

# Goal

The game boots and works without any download. Optionally the player fetches extra content packs (video, audio, map) from a configurable server. The game repo never holds these assets.

# What the code does today (relevant facts)

- Data packs are `sdl_*.dat` files loaded by `Graphics` / `cDataPack` from `GameDir` (`settings.ini`, `[DATAFILE]`). Audio comes from `sdl_audio.dat` (`cDataPack.cpp`, `MIX_LoadAudioWithProperties`), so an audio pack is just another `D2TM` pack file.
- PR #1405 shows the Introduction button only if `std::filesystem::exists("intro.pak")` (relative to the working directory) and plays it via `VideoFlow` / `cVideoState`. The detection is a plain file check, so a downloader only has to put the file in the right place.
- Skirmish maps are `.ini` files found with `std::filesystem::directory_iterator` over `skirmish/` (`cPreviewMaps::loadSkirmishMaps`, `cPreviewMaps.cpp:295`). One scan root today.
- A per-user writable dir already exists: `SDL_GetPrefPath("D2TM", "Dune II - The Maker")` (`cGame_logic.cpp:684`, holds `campaign-progress.ini`), including the UTF-8 to `std::filesystem::path` handling worth reusing.
- No HTTP code, no threads (`std::thread`, `SDL_Thread`) and no hashing exist in `src/`. SDL3 has no HTTP client.
- Dependencies: SDL3 family via pkg-config (macOS) or `find_package` (others); Windows uses MSYS2 packages listed in `build_pr.yml`, Ubuntu via `install_dependencies_ubuntu.sh`, macOS via brew.

# Proposed design

## 1. Configuration (`settings.ini`)

New section, all optional, documented in `resources/bin/settings.ini`:

```ini
[DOWNLOAD]
# Server that hosts the content packs. Leave empty to hide the downloader.
Host=https://example.org
# Directory on the server that holds manifest.ini and the pack folders
BaseDir=d2tm/v1
```

Manifest URL = `Host` + `/` + `BaseDir` + `/manifest.ini`. HTTPS only; `http://` refused unless a developer flag is set. Empty `Host` means the menu entry is not shown, so a release can ship without any server.

## 2. Server layout (expected directory structure)

```
<BaseDir>/manifest.ini
<BaseDir>/video/intro.pak
<BaseDir>/audio/sdl_music.dat
<BaseDir>/maps/<file>.ini
```

One directory per pack type: `video/`, `audio/`, `maps/`. A future type is a new folder plus a new `type=` value.

## 3. Manifest format

INI (the code base already has `cIniFile`; no JSON dependency needed). One section per pack:

```ini
[manifest]
format=1
minGameVersion=0.9.0

[intro]
type=video
file=video/intro.pak
title=Introduction movie
size=48211234
sha256=<64 hex chars>
version=1

[music-pack-1]
type=audio
file=audio/sdl_music.dat
title=Extra music
size=...
sha256=...
version=1
```

- `format` lets the game refuse manifests it cannot parse. `minGameVersion` hides packs that need a newer game.
- Per-file `sha256` and `size`. SHA-256 is small to vendor (one public domain header, about 100 lines), so no crypto dependency is needed for hashing. HTTPS (TLS in the HTTP library) protects against tampering in transit; the hash protects against truncated or corrupted downloads and a wrong file on the server. The manifest is trusted because it comes over HTTPS from the configured host. Signing the manifest is not proposed (see open question 4).
- `version` is an integer; a pack is "update available" when the manifest version is higher than the installed one.

## 4. Where files land

- **Never** into `bin/` or the install directory: it may be read-only (macOS app bundle, Program Files), and `create_release` regenerates it.
- Into a `packs/` subfolder of the user dir from `SDL_GetPrefPath` (same base as `campaign-progress.ini`): `<pref>/packs/video/intro.pak`, `<pref>/packs/audio/...`, `<pref>/packs/maps/...`.
- Installed state is stored in `<pref>/packs/installed.ini` (id, version, sha256), written atomically (temp file + rename), the same pattern as `CampaignProgress`.
- Lookup order for every consumer: user `packs/<type>/` first, then the existing relative path. A player or release builder can still drop `intro.pak` next to the binary, and PR #1405 keeps working unchanged.
- A small `PackStore` class (new class, no `c` prefix) answers "where is pack X, if installed?". Consumers never build paths themselves.

## 5. Detecting installed packs

- Video: PR #1405 replaces `std::filesystem::exists("intro.pak")` with a `PackStore` lookup. The Introduction button stays hidden when it finds nothing. Same for the future archive format (#1687); the downloader does not care what is inside the file.
- Audio: `ContextCreator` loads `GFXAUDIO` today; an extra audio pack is loaded additionally if present at startup. A pack installed during a session needs a restart to be used (first version).
- Maps: `cPreviewMaps::loadSkirmishMaps` scans `skirmish/` plus `<pref>/packs/maps/` (second root).
- Cheap at startup: only `installed.ini` and file existence are checked, no network.

## 6. HTTP library options

| Option | Pros | Cons |
|---|---|---|
| **libcurl** (recommended) | Mature, TLS, redirects, resume, progress and abort callbacks; `mingw-w64-x86_64-curl` (MSYS2), `libcurl4-openssl-dev` (apt), brew `curl`; `find_package(CURL)` works everywhere | One new dependency in 3 install scripts and CI; the Windows release must ship the curl DLLs (as with the SDL DLLs today) |
| cpp-httplib (single header) | Header only, easy to vendor | HTTPS needs OpenSSL or mbedTLS anyway, so no real dependency saving; blocking API, weaker progress/cancel story |
| Platform APIs (WinHTTP, NSURLSession) | No third-party libs, OS certificate store | Three code paths (Objective-C++ on macOS), Linux has no equivalent so libcurl is needed there anyway |
| SDL_net | Same family as SDL | No HTTP or TLS, not a fit |

Recommendation: libcurl behind a small `HttpClient` interface (`get(url)` and `download(url, path, progress, cancelFlag)`), so a test fake can stand in and the library can be swapped. CMake option `D2TM_DOWNLOADER` (ON where curl is found, otherwise OFF with a status message): without curl the game still builds and the menu entry is hidden. That keeps the dependency optional for contributors.

## 7. Threading

- One worker thread (`std::jthread`, stop token for cancel). The game loop (`thinkFast/Normal/Slow`) never blocks on the network.
- Shared state is a small struct with atomics (`state`, `bytesDone`, `bytesTotal`) plus a mutex-guarded error string. The UI state reads it every frame; the worker never touches SDL rendering or game objects.
- Download to `<name>.part`; on completion verify size and SHA-256, then rename. Leftover `.part` files from a crash are deleted on the next attempt (resume via HTTP Range is a later polish step).
- One download at a time. The worker is stopped and joined on cancel and on shutdown (`cGame::shutdown`).

## 8. Offline and failure behaviour

- Nothing in the game depends on the network. All failures stay inside the downloader screen.
- Manifest fetch fails (no network, DNS, 404, timeout of about 10 s): "Could not reach the server" with Retry and Back. No background retry loops.
- Download fails midway: delete the `.part`, show the reason, offer Retry.
- Hash or size mismatch: delete the file, show "Download was corrupted", never install it.
- Disk full or no write permission: show the path and the error.
- Installed packs keep working when the server is unreachable or gone.
- A pack the game cannot use (`minGameVersion`, unknown `type`) is skipped and logged.
- No automatic downloads and no background update checks: the player always starts a download explicitly (privacy, bandwidth, no surprises at boot).

## 9. UI flow

- Main menu entry "Downloads" (hidden when `Host` is empty or the build has no downloader). Alternatively under Options if the main menu gets too full (it gains Introduction in #1405).
- `DownloadState` (new `cGameState`) reached through the existing state machine (`setNextStateToTransitionTo`), using the existing `GuiTheme` widgets:
  1. Opens, fetches the manifest on the worker, shows "Contacting server...".
  2. Lists packs: title, type, size, status (Not installed / Installed / Update available).
  3. Select a pack, click Download: progress bar with MB done/total and a Cancel button (Escape also cancels).
  4. On success the row turns Installed; failures follow section 8.
- Optional later: an Uninstall button that deletes the pack file and its `installed.ini` entry.
- Any key binding added goes in `keys.md` and `resources/bin/settings.ini` (repo rule).

## 10. Testing

- Catch2: manifest parser (valid, missing keys, bad format number), SHA-256 against known vectors, `PackStore` lookup order in a temp directory, `installed.ini` round trip.
- A fake `HttpClient` for the download logic (success, mismatch, cancel). No test needs a real network or an SDL window, in line with the existing tests.

# Suggested PR split

Each PR is small and useful on its own; the game works without a server throughout.

1. **PackStore**: user pack dir, `installed.ini`, lookup order. PR #1405 uses it instead of the `intro.pak` file check. Tests.
2. **Maps scan a second root** (`<pref>/packs/maps/`) and extra audio pack load at startup.
3. **Manifest parser and SHA-256** (pure logic, no network). Tests.
4. **HttpClient with libcurl**: CMake option `D2TM_DOWNLOADER`, install scripts and CI updated, download-to-file with progress and cancel, `.part` then verify then rename.
5. **`[DOWNLOAD]` settings** (Host, BaseDir) and the `DownloadManager` worker (`std::jthread`, atomics).
6. **`DownloadState` UI** and the menu entry (hidden without Host).
7. **Polish**: resume via Range, update detection by version, uninstall, audio reload without restart.

PRs 1 to 3 need no new dependency, so they can start before Stefan has a server.

# Open questions for Stefan

1. libcurl as the optional dependency, or a platform-API route? (Recommendation: libcurl.)
2. Menu placement: main menu "Downloads" or under Options?
3. Map packs: zip (needs an unzip dependency or a vendored miniz) or loose `.ini` files, one `file=` line each in a manifest section? (Recommendation: loose files first.)
4. Is HTTPS plus per-file SHA-256 enough, or should the manifest be signed too? (Recommendation: enough for v1.)
5. Legal: the intro movie is EA/Westwood material (see the Data agent's intro.pak analysis). Hosting it publicly is Stefan's call; the downloader itself is content agnostic.
6. Where does the pack builder live? (Recommendation: Data repo, one script producing the packs and `manifest.ini` with hashes.)
