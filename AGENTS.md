# AGENTS.md

Project rules for every AI coding agent (Claude Code, Codex, Gemini, Antigravity). This file is the
single source: `CLAUDE.md` and `GEMINI.md` only point here. Change a rule here, not there, and keep
this file under 24,000 bytes, because Antigravity cuts off anything after that.

## What this is

Tender for Frigate: native clients for the self-hosted video recorder
[Frigate NVR](https://frigate.video). One repo, two apps with the same screens:

| Folder | What | Built with |
| --- | --- | --- |
| `ios/` | iPhone, iPad and Mac (Mac Catalyst) app, widgets, notification extension | SwiftUI, Swift 5 mode, iOS 17+, Xcode 26, **no third-party dependencies** |
| `android/` | Android phone, tablet and Android TV app; a port of the iOS app | Kotlin, Jetpack Compose, Material 3, minSdk 28, compileSdk 37 |
| `relay/` | Push relay between Frigate and APNs/FCM | Node without dependencies (`server.mjs`) and a Cloudflare Worker (`cloudflare/`) |
| `site/` | Landing page on GitHub Pages | Static HTML/CSS/JS, no build step |
| `scripts/` | Generators for assets both apps share | Python |

Tender is independent: never suggest that it is made or endorsed by the Frigate project.

## Ground rules

1. **Both apps, always.** A feature or fix in one app belongs in the other too, unless the platform
   does not allow it. If it really is platform-only, say why.
2. **Follow Frigate.** Names, flows, capitalisation and API use come from Frigate's own web UI. Its
   source is expected in `../frigate`, next to this repo. If it is not there, say so and look the
   behaviour up in Frigate's repository; do not guess an endpoint or a payload.
3. **Read [docs/UX.md](docs/UX.md) before building or changing UI**, and follow it (on Android,
   adapted to Material 3). A screen that breaks one of its rules is a bug.
4. **Every new string in all six languages, in both apps** (see [Strings](#strings)).
5. **Older servers keep working.** Features show only on Frigate versions that have them and only
   to the roles Frigate shows them to (see [Versions and roles](#versions-and-roles)).
6. **Leave build, signing and release files alone** (`project.pbxproj` settings, Gradle files,
   entitlements, `ios/scripts`, `android/scripts`) unless the task is about them.
7. **Mockup first** for new screens and bigger UI changes: iPhone portrait and landscape, iPad and
   Mac where they differ.
8. Something that does not work reliably is left out, not shipped half-working.

## Read before you work on…

| Task | Read |
| --- | --- |
| Any UI | [docs/UX.md](docs/UX.md) |
| Android code, or porting from iOS | [android/docs/PORTING.md](android/docs/PORTING.md) |
| Playback, HEVC, certificates, headers, live objects | README.md, "Implementation notes" |
| Client certificates / custom proxy headers | [docs/client-certificates.md](docs/client-certificates.md), [docs/custom-headers.md](docs/custom-headers.md) |
| Push relay | [relay/README.md](relay/README.md), [relay/cloudflare/README.md](relay/cloudflare/README.md) |
| Android releases | [docs/android-testing.md](docs/android-testing.md) |
| Landing page | [PRODUCT.md](PRODUCT.md) and `.impeccable/surfaces/site-index-html.md` |
| A pull request | [CONTRIBUTING.md](CONTRIBUTING.md), `.github/pull_request_template.md` |

## Commands

### Android (from `android/`; on Windows `gradlew.bat`)

```bash
./gradlew :app:assembleDebug        # app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:installDebug         # on the running emulator or device
./gradlew :app:testDebugUnitTest    # all unit tests (JUnit 4, on the JVM)
./gradlew :app:testDebugUnitTest --tests "nl.wiebenieuwenhuis.tender.api.ServerAddressTest"
./gradlew :app:lintDebug            # fails on main already, see below
adb shell am start -n com.nda.fg/nl.wiebenieuwenhuis.tender.MainActivity
```

Needs JDK 17+ and Android SDK platform 37. If Gradle cannot find the SDK, set `ANDROID_HOME` or put
`sdk.dir` in `android/local.properties` (not in git). Without `app/google-services.json` the app
builds normally, but without push.

`lintDebug` fails on a clean checkout (583 errors in December 2026, without a baseline): 558 are
object and sound names in `labels.xml` that only Russian and Vietnamese translate, the rest older Compose and API
findings. Compare with that before you blame your change, and add no new ones. Report:
`app/build/intermediates/lint_intermediate_text_report/debug/lintReportDebug/lint-results-debug.txt`.

### iOS (macOS only)

```bash
open ios/Frigate.xcodeproj
xcodebuild -project ios/Frigate.xcodeproj -scheme Frigate -configuration Debug \
  -destination 'generic/platform=iOS Simulator' build
xcodebuild -project ios/Frigate.xcodeproj -scheme Frigate -configuration Debug \
  -destination 'platform=macOS,variant=Mac Catalyst' build
```

There is no iOS test target; check changes in the Simulator. On Windows and Linux the iOS app cannot
be built: write the Swift side anyway, and report it as **not compiled and not tested**.

### Relay (from `relay/cloudflare/`)

```bash
npm test                                             # crypto and HTTP/2 client, no install needed
npx wrangler dev                                     # Worker on http://localhost:8787
node test/contract.test.mjs http://localhost:8787    # HTTP contract; also runs against server.mjs
```

In this fork `.github/workflows/android-release.yml` tests the Android app on every push to `develop`.
Nothing checks the iOS app, and the original repo has no CI for the apps: build and test yourself.

### Testing by hand

Deep links open any screen on both platforms (`adb shell am start -a android.intent.action.VIEW -d
"<link>"`, or `xcrun simctl openurl booted "<link>"`):

```
frigate://add?url=http://192.168.1.21:8971&name=Home
frigate://live | review | explore | chat | settings
frigate://camera/<camera>[?server=<name>]
frigate://playback/<camera>[?day=yyyy-MM-dd&review=<id>&view=timeline]
frigate://event/<review id>
```

On the Android emulator the network scan finds nothing; type the server's address. Test against
Frigate 0.18 at least, and 0.19 for what 0.19 changed.

## Architecture

The two apps mirror each other: the same concepts under the same names. To find the counterpart of a
piece of code, search the other app for the type or function name.

| Concept | iOS (`ios/Frigate/`) | Android (`…/nl/wiebenieuwenhuis/tender/`) |
| --- | --- | --- |
| App state: servers, scope, preferences | `AppModel` (`App/AppModel.swift`), `@Observable @MainActor`, from the environment | `AppModel` (`app/`), a singleton `object` |
| One server, live | `ServerConnection` (also in `AppModel.swift`) | `ServerConnection` (`app/`) |
| Saved servers and secrets | `ServerStore.swift`, Keychain | `ServerStore.kt`: `Prefs`, `Secrets` (`EncryptedSharedPreferences`) |
| HTTP API | `FrigateClient`, extended in `API/<Feature>API.swift` | `FrigateClient`, extended in `api/<Feature>Api.kt` |
| Models | `Models.swift`, `Decodable` | `Models.kt`, lenient `JsonElement` helpers |
| Navigation | `Views/Routes.swift`: `Hashable` routes, `appDestinations()` | `ui/Routes.kt`: `@Serializable` routes, `LocalNav`, `ItemCache` |
| Screens | `Views/` | `ui/<feature>/`, one package each |
| Building blocks | `Components/`, `App/Theme.swift` | `ui/components/`, `ui/theme/` |
| Live video | `NativeLivePlayer`, `LivePlayerView` | `NativeLivePlayer`, `LivePlayerView` (`ui/live/`), `assets/live_player.html` |
| Recordings | `RecordingPlayer`, `RecordingMap` (in `PlaybackView.swift`) | `ui/playback/` |
| Push | `App/Push.swift`, `NotificationService/`, `Shared/` | `push/` |
| Widgets | `ios/Widgets/` | `widgets/` |
| TV | – | `ui/tv/`, `ui/components/Tv.kt` |

### How data flows

- **`AppModel` → `ServerConnection` → `FrigateClient`.** `AppModel` holds one `ServerConnection` per
  saved server; the scope chooses whether the tabs show one server or all. Screens must therefore
  work with several servers: key camera state by server *and* camera, never by camera name alone.
- **Connecting** tries the home and the remote address at the same time and prefers home. The client
  can be replaced when the network changes: do not keep a `FrigateClient` in a screen, ask the
  connection for it.
- **Live state** (motion, tracked objects, switches) comes over Frigate's websocket:
  `camera_activity` once on connecting, then `events` and `<camera>/motion`. While the socket is
  down, the app polls events in progress instead.
- **Config changes** go through `setConfig` (`PUT api/config/set`) with only the changed keys. An
  `updateTopic` applies the change at once, otherwise it needs a restart. `ConfigTopics` knows which
  section takes which topic; it exists in both apps, so keep the two the same.

### Traps

- **All requests go through `FrigateClient`.** It adds what Frigate and proxies need:
  `X-CACHE-BYPASS` on reads (Frigate's nginx keeps answers for 5 seconds), `X-CSRF-TOKEN` on writes
  (rejected without it), the login cookie, client certificate, proxy headers, and errors for login
  pages of a proxy. On Android everything (API, Coil, ExoPlayer, websockets) uses the one OkHttp
  client in `Http.client`; do not make another (only the connect screen's test has its own).
- **AVPlayer cannot present a client certificate or play `hev1`.** On iOS recordings and clips go
  through `HLSProxy` (127.0.0.1), which solves both. Never give AVPlayer a raw Frigate URL: take it
  from `FrigateClient` or pass it through `ClientCertificate.playable(url)`.
- **Recordings play in one-hour chunks**, since Frigate's `/vod` answers 503 for ranges over about
  three hours. A playlist skips gaps, so convert between clock time and player time only with
  `RecordingMap`.
- **Ask for motion activity per camera.** For several at once Frigate merges them into one series.
- **iOS extensions run in their own process**: no app Keychain items, no session delegate. What they
  need goes through `ios/Shared/` (`PushShared`, `ServerAccess`).
- **The relay has two implementations of one HTTP contract** (`server.mjs`, `cloudflare/`): change
  both. An unknown subscription answers 410, and Frigate then drops it for good. The relay must
  never be able to read a notification.
- **Android's version code is the commit count**, so a shallow clone gives a wrong one.

### Versions and roles

- Version checks: `client.serves019`, `servesCases`, `servesMotionSearch` (0.18) and the like. Add
  one next to these; compare with `versionAtLeast`, never as text ("0.9" > "0.18").
- Admin only: `ServerConnection.isAdmin`. Without authentication Frigate has no role, and everyone is
  admin. Hide such an action from viewers, or show it disabled where they still need the state.
- Viewers may see only some cameras, while `/api/config` lists them all: respect `allowedCameras`
  (`maySee` on iOS).
- Cameras and zones show their `friendly_name`, otherwise the name tidied up (`FrigateNames` on iOS,
  `Format` on Android); never the raw name.

## Code conventions

**Both**

- Match the code around you: short doc comments that say *why*, or which Frigate behaviour or version
  it copies, in plain English.
- Reuse before you build. iOS: `ScreenTitle`, `Chip`, `ToggleRow`, `PickerRow`, `ServerBadge`,
  `EmptyStateView`, `DestructiveMenuLabel`, `textPrompt`, `fittedSheet`. Android: `ScreenScaffold`,
  `ProgressButton`, `ConfirmDialog`, `ErrorBanner`, `SwitchRow`, `ChoiceRow`, `ServerBadge`,
  `DestructiveMenuItem`.
- Colours come from the theme with a light and a dark value (`Theme` on iOS,
  `MaterialTheme.colorScheme` on Android). Video and everything drawn on it stays dark.

**iOS**

- Observation (`@Observable`), not `ObservableObject`. Async work with async/await.
- The project uses synchronized folders: a new `.swift` file in `ios/Frigate/` joins the target by
  itself. Do not edit `project.pbxproj` for it.
- Guard newer APIs with `#available` and a fallback for iOS 17. Name both platforms where it matters
  (`iOS 26.0, macCatalyst 26.0`). Mac-only code: `#if targetEnvironment(macCatalyst)`.
- A menu over a playing video must not read the player's clock; wrap it in `Stable`.

**Android**

- Compose snapshot state in plain classes; screens load with `LaunchedEffect`. Navigate with
  `LocalNav.current.navigate(route)`, after `ItemCache.put(item)` when the next screen shows an object
  you already have.
- A feature keeps its private routes and `NavGraphBuilder.<feature>Destinations()` in its own package.
- Check `Tv.isTv` for every UI change: the TV has its own screens in `ui/tv/`, works with a remote
  (focus, arrows, OK), and leaves out what needs touch or a keyboard.
- Dependency versions live in `gradle/libs.versions.toml`; its comments explain the pins.

## UX rules that are broken most often

The full list is [docs/UX.md](docs/UX.md); this does not replace it.

- What waits for Frigate shows a spinner **in the control that started it** and disables that control.
- What changed shows at once and stays; a deleted item does not come back on the next refresh.
- A failed load says so, with Try again. It never looks like an empty result.
- Problems show at the top of their own screen, only while something is wrong.
- Every delete confirmation has a Cancel button; destructive menu items are red.
- On/off settings are switches. Text in buttons and chips never wraps, in any of the languages.
- With more than one server, everything that belongs to a server says which one.
- Nothing flickers or jumps while a video plays.
- The video controls are the same on Live, Playback, events, exports and motion review: check a
  change on all of them, in portrait and landscape, and on iPad and Mac.

## Strings

English in the code, translated into **Dutch, German, Hungarian, Russian and Vietnamese**.

| Language | Address | Frigate's own terms (Live, Review, Explore, Alerts, Detections) |
| --- | --- | --- |
| Dutch (`nl`) | as the existing strings | as the existing strings |
| German (`de`) | "du" | Live, Überprüfen, Erkunden, Alarme, Erkennungen |
| Hungarian (`hu`) | informal "te" | Élő, Áttekintés, Felfedezés, Riasztások, Észlelések |
| Russian (`ru`) | formal "вы" | Эфир, Обзор, Поиск, Тревоги, Обнаружения |
| Vietnamese (`vi`) | "bạn" | Trực tiếp, Xem lại, Khám phá, Cảnh báo, Phát hiện |

- **iOS:** `ios/Frigate/Localizable.xcstrings`, keyed by the English text; outside views use
  `L("…")`. Widgets, the notification extension and `Shared/Labels.xcstrings` have their own
  catalogs. A string that needs no translation gets `"shouldTranslate": false`.
- **Android:** `res/values/strings_<feature>.xml` and the same file in `values-nl`, `values-de`,
  `values-hu`, `values-ru` and `values-vi`, names prefixed with the feature (`review_mark_reviewed`). Outside
  composables use `L(R.string.x)` and `Lq(R.plurals.x, n, n)`.
- Placeholders: iOS `%@` and `%lld` are `%1$s` and `%1$d` on Android. Russian plurals need `one`,
  `few`, `many` and `other`; Vietnamese has only `other`.
- Use the same translation in both apps. `android/tools/nl.sh "text"` looks up the iOS app's Dutch.
- Read and write these files as UTF-8 (on Windows, `python -X utf8`), and edit only the entries you
  change: a rewritten catalog makes the diff unreadable.

## Generated files

Do not edit these by hand; change the script and run it.

- `LucideIcons.json` in both apps: `scripts/lucide-icons.py` (needs `../frigate/web` with its
  `node_modules`).
- Notification sounds in both apps: `scripts/notification-sounds.py` (needs macOS and numpy).

## Branches in this fork

`upstream` is the original repo (`sweebee/tender`), `origin` is this fork.

| Branch | For |
| --- | --- |
| `main` | An exact copy of `upstream/main`. Never commit or merge own work here |
| `develop` | The fork's own version; it always builds, and APKs come from it |
| `feature/<name>`, `fix/<name>` | One subject each, from `develop`, merged back into `develop` |

- Check the current branch before you edit or commit. Do not work on `main`.
- New upstream version: on `main`, `git pull --ff-only upstream main` and `git push origin main`; then
  on `develop`, `git merge main`. If `--ff-only` fails, `main` has commits of its own: stop and say so.
- After such a merge, translate the new strings into Vietnamese, then build and run the unit tests
  before you push `develop`.
- On `main`, never use a bare `git push`: it tracks `upstream`.
- A change meant for the original repo gets its branch from `main`, without this fork's own files
  (`AGENTS.md`, `GEMINI.md`, the changed `CLAUDE.md`).
- The fork's Android app is **FG**, `applicationId` `com.nda.fg`, so it installs next to Tender. The code
  keeps the `nl.wiebenieuwenhuis.tender` namespace, for easy merges: do not rename packages or classes.
  A string from upstream that says "Tender" for this app says "FG" here, in all six languages; the
  about line keeps the credit to Tender. Never change `applicationId`: that makes it another app.
  iOS keeps the name Tender and its bundle ID, as the fork does not build it.
- FG's icon comes from `design/icon-fg/`: the launcher icon is a vector (`drawable/ic_launcher_foreground.xml`),
  the app lock icon and the TV banner are PNGs. Keep them when upstream changes its own icon.
- Do not rewrite `develop` once it is pushed.
- Push notifications use the fork's own Firebase project and its own relay (`relay/cloudflare`), not
  the original author's: `PushManager.RELAY_URL` must stay the fork's address after a merge. CI reads
  `google-services.json` from the secret `GOOGLE_SERVICES_JSON`.
- Every push to `develop` publishes a signed release APK on the fork's Releases page, so push only what
  works. The key is `~/.android-keys/tender-upload.jks` on the owner's computer and the repository
  secrets `ANDROID_KEYSTORE_BASE64` and `ANDROID_KEYSTORE_PASSWORD`; never print or commit them, and
  never make a new key: phones refuse an update signed with another one.

## Git, releases and secrets

- **Commit messages** say in one plain sentence what changes for the user, with `iOS:` or `Android:`
  in front when it concerns one app. Work for an issue names it: "Keyboard shortcuts in playback
  (#19)". Never "Fixes #19" or "Closes #19": the issue stays open until the user closes it.
- One subject per pull request, rebased on the latest `main`. Say what you tested (devices, Frigate
  version) and what you did not.
- **Releases** (`ios/scripts/testflight.sh`, `ios/scripts/distribute.py`,
  `android/scripts/play-upload.py`, `wrangler deploy`) publish to real users: run them only when the
  user asks for exactly that.
- Keys live outside the repo (`~/.appstoreconnect`, `~/.android-keys`, `~/.play`, Wrangler secrets).
  Never commit `google-services.json`, `relay.env`, `.dev.vars`, `*.p8` or `*.jks`.
- Never put a real server address, host name, camera login or picture of people in code, tests,
  screenshots or commit messages.

## Before you say it is done

- [ ] The other app has the change too, or you said why not
- [ ] Strings are in all six languages, in both apps
- [ ] Checked against docs/UX.md: waiting, errors, viewers, several servers, light and dark
- [ ] Works on older Frigate versions, and on Android TV when the screen exists there
- [ ] Android builds and its unit tests pass; iOS builds, or you said that you could not build it
- [ ] You reported what you did not test
