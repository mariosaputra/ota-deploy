# ota-deploy

Install your **iOS** and **Android** builds on your phone straight from a browser —
no TestFlight, no Play Console, no App Store Connect. One command builds the app,
generates a clean install page (with an auto changelog from git), and serves it
privately over your **Tailscale** network — so you can ship builds to your phone
straight from your laptop or a remote session.

```
you (iPad/laptop)  ──run script──▶  Mac  ──Tailscale HTTPS──▶  your phone's browser ──▶ Install
```

- **iOS**: builds an **ad-hoc** `.ipa` + OTA `manifest.plist`, install via Safari (`itms-services://`).
- **Android**: builds an **APK**, install by tapping the download.
- **Multi-project**: every project gets its own URL path (`/<slug>/`); they all share one server, so many can be live at once.
- **Auto changelog**: each build lists the git commits since the previous build.
- **Optional Telegram ping** when a build is ready.

---

## 1. One-time setup (per machine)

You need: **macOS** with **Xcode** (iOS) and/or **Android SDK + Gradle** (Android),
**python3** (preinstalled on macOS), and **Tailscale**.

### Enable Tailscale Serve
The phone reaches the Mac over Tailscale, with a real HTTPS cert (required for iOS OTA).

1. Install Tailscale on the **Mac** and the **phone**, signed into the same tailnet.
2. Enable **HTTPS / MagicDNS / Serve** in the admin console: <https://login.tailscale.com/admin/settings/features>
   (or just run a build once — the script prints the exact enable link if it's off).
3. Find this Mac's hostname: `tailscale status` → e.g. `your-mac.tailnet.ts.net`. Put it in `TS_HOST`.

> **macOS note:** the App Store / GUI Tailscale can't serve a folder directly
> ("Path serving is not supported on macOS"). This script works around it by
> running a tiny local web server and pointing `tailscale serve` at it. Nothing
> for you to do — just know that's why a `python3 -m http.server` process exists.

### iOS only — register your device
An ad-hoc build only **launches** on devices whose **UDID** is in the provisioning profile.

1. Get the phone's UDID (Settings → General → About, or Finder/Xcode Devices).
2. Add it at <https://developer.apple.com/account/resources/devices/list>.
3. Signing is automatic — the script passes `-allowProvisioningUpdates`, so Xcode
   regenerates the profile including registered devices on the next build.

Ad-hoc builds use the real **App Attest / Play Integrity** providers (unlike the
simulator), so attestation/App-Check-style calls behave like production.

### Android only — allow sideloading
On the phone, the first time you tap an APK, allow **"Install unknown apps"** for
Chrome/Files. Note: you can't install a **release**-signed APK over a **debug**-signed
one (or vice-versa) — uninstall first. Pick one signing flavor for testing.

---

## 2. Configure a project

```bash
cd /path/to/ota-deploy           # wherever you cloned this repo
cp ota.conf.example myapp.conf   # one config file per project
$EDITOR myapp.conf
```

Set the values for your app. Minimum:

| Key | What |
|-----|------|
| `APP_NAME` | Title on the install page |
| `APP_SLUG` | **Unique** URL path per project (`/<slug>/`). Defaults to a sanitized `APP_NAME`. |
| `PLATFORMS` | `ios`, `android`, or `ios android` |
| `TS_HOST` | This Mac's Tailscale name (same for all your projects) |
| `PORT` | Local proxy port — **keep identical across projects** (one shared server) |
| iOS | `IOS_PROJECT` (or `IOS_WORKSPACE`), `IOS_SCHEME`, `IOS_BUNDLE_ID`, `IOS_TEAM_ID` |
| Android | `ANDROID_PROJECT_DIR`, `ANDROID_GRADLE_TASK`, `ANDROID_APK_GLOB` |

You can keep all your `*.conf` files here (they're git-ignored), or drop an
`ota.conf` inside each project repo and run the script from there.

---

## 3. Run

```bash
# Build everything in PLATFORMS and publish the page:
./ota-deploy.sh myapp.conf

# From a project dir that has its own ./ota.conf:
/path/to/ota-deploy/ota-deploy.sh

# Just one platform this run:
./ota-deploy.sh myapp.conf --ios
./ota-deploy.sh myapp.conf --android

# Skip the build, publish an artifact you already made:
./ota-deploy.sh myapp.conf --ipa ~/Desktop/MyApp.ipa
./ota-deploy.sh myapp.conf --apk ~/Desktop/app-debug.apk

# Override this build's changelog text (default = git commits since last build):
./ota-deploy.sh myapp.conf -m "hotfix: crash on scan"

# Re-start serving without building (e.g. after a Mac reboot):
./ota-deploy.sh myapp.conf --serve-only
```

When it finishes it prints:
```
✅ Build 7 ready (ios android) → https://your-mac.tailnet.ts.net/myapp/
```
Open that URL on your phone (Safari for iOS, Chrome for Android) → install.

---

## 4. Any framework (custom build hooks)

By default the tool runs `xcodebuild` (iOS) and `./gradlew` (Android) — perfect for
native, KMP, React Native, Capacitor, etc. For frameworks with their own build CLI
(Flutter, .NET MAUI, Unity, Tauri…), set a **build hook** and the tool runs your
command, then picks up the produced artifact via a glob. The publish/install/changelog
pipeline is identical regardless.

```bash
# myapp.conf — Flutter example, fully hands-off:
PLATFORMS="ios android"
PRE_BUILD="flutter pub get"
IOS_BUILD_CMD="flutter build ipa --release"
IOS_IPA_GLOB="build/ios/ipa/*.ipa"
ANDROID_BUILD_CMD="flutter build apk --release"
ANDROID_APK_GLOB="build/app/outputs/flutter-apk/*.apk"
GIT_REPO="/path/to/flutter/project"      # also the default cwd for the build commands
```

| Hook | When it runs |
|------|--------------|
| `PRE_BUILD` | Once, before any platform (deps/codegen). cwd = `PRE_BUILD_DIR` or `GIT_REPO`. |
| `IOS_BUILD_CMD` + `IOS_IPA_GLOB` | Replaces xcodebuild for iOS; cwd = `IOS_BUILD_DIR` or `GIT_REPO`. |
| `ANDROID_BUILD_CMD` (+ `ANDROID_APK_GLOB`) | Replaces gradle for Android; cwd = `ANDROID_BUILD_DIR` or `ANDROID_PROJECT_DIR`. |

If you'd rather build manually, `--ipa` / `--apk` still bypass everything and just
publish a finished artifact.

## 5. How multi-project works

All projects publish under one shared server at `~/.ota-deploy/public/<slug>/`,
served at `https://<TS_HOST>/<slug>/`. Because they share the same `PORT`, the
first build starts the server and the rest just reuse it. Examples:

```
https://your-mac.tailnet.ts.net/appone/   ← project A
https://your-mac.tailnet.ts.net/apptwo/   ← project B  (both live at once)
```

Just give each project a unique `APP_SLUG`. Per-project state (build number,
changelog history) lives in `~/.ota-deploy/state/<slug>/`.

---

## 6. Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| **"refused to connect"** on phone | Serve not running → `./ota-deploy.sh <conf> --serve-only`. Also confirm the **Tailscale app is connected on the phone**. |
| **Can't resolve the hostname** | Phone not on the tailnet, or MagicDNS off. |
| **"Path serving is not supported on macOS"** | Expected for GUI Tailscale; the script already proxies a local server, so ignore if builds still serve. |
| iOS **installs but won't open** | Device UDID not in the profile → register it, rebuild. |
| iOS **"Unable to install"** | App Attest / cert issue, or `IOS_EXPORT_METHOD` wrong for your Xcode (`release-testing` vs `ad-hoc`). |
| Android **"App not installed"** | Signature mismatch with an existing install → uninstall first; or AAB instead of APK (must be APK). |
| Page loads but **build is stale** | Browser cache — pull to refresh; the files are regenerated each run. |
| After **Mac reboot** | The local server isn't a daemon → `--serve-only` once to restart it (Tailscale's proxy config persists). |

---

## Files

```
ota-deploy.sh        the script
template.html        install page (iOS + Android buttons rendered as needed)
ota.conf.example     copy → <project>.conf and edit
~/.ota-deploy/       generated: public/<slug>/ (served) + state/<slug>/ (build #, changelog)
```

---

## License

[MIT](LICENSE) © Mario Saputra
