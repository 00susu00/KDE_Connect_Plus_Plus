# KDE Connect++ (Android)

Personal build of the official KDE Connect Android app with a Shizuku-based clipboard bridge, so
clipboard sync keeps working in the background on ROMs that block background clipboard access
(ColorOS and similar).

[Download the latest signed APK](https://github.com/00susu00/KDE_Connect_Plus_Plus/releases/latest)

This unofficial fork builds on [Night5449791/KDE Connect++](https://github.com/Night5449791/KDE_Connect_Plus_Plus).
The [upstream version](.kde-version) tracks stable [KDE Android tags](https://github.com/KDE/kdeconnect-android/tags).
Weekly sync applies new stable changes and stops on conflicts. Sync or manual dispatch of Build on master runs tests and publishes a signed APK and SHA-256 checksum. Ordinary pushes and PRs do not publish.

## Differences from upstream

- **Clipboard through Shizuku.** A Shizuku UserService watches and writes the primary clip with
  the shell identity. On Android 10+ a background app cannot observe other apps' clipboard
  writes; upstream works around that by parsing logcat with `READ_LOGS`, which most ROMs block.
  - Shell mode (adb / wireless debugging): the service uses `ClipboardManager` directly.
  - Root / Sui mode: uid 0 must never attach to the clipboard (Android 12+ wipes it), so the
    service runs `cmd clipboard` instead.
- **Auto relaunch.** The Shizuku binder-received callback rebinds the UserService and restarts
  `BackgroundService`, so clipboard sync and device connections recover after a Shizuku or
  system restart without opening the app.
- **No echo.** A value written locally because a remote device sent it is not sent back.

The package name stays `org.kde.kdeconnect_tp` on purpose. This build replaces the official app
and cannot coexist with it. Check pairing and settings before switching. Official builds
use a different signing key. Debug builds with the .debug suffix can coexist.
The shell watchdog attempts to exempt the app from battery and background restrictions.

Release signing certificate SHA-256: 686BB6253C3353A73E76D9135C0741D70B59F5DC85B3A6706E2E756F930FD7C6

## Build

```
./gradlew testDebugUnitTest assembleRelease
```

CI is `.github/workflows/build.yml` (unit tests + release APK). It needs JDK 21 and
Android SDK platform 37.

## On the phone

1. Install and start [Shizuku](https://shizuku.rikka.app/) (adb or root).
2. KDE Connect++ → clipboard plugin settings → grant Shizuku permission.
3. The status line reads "Running. Background clipboard sync is active."

Copy on either side; both directions sync without the app in the foreground.

## License

GPL-2.0-only OR GPL-3.0-only OR LicenseRef-KDE-Accepted-GPL, same as upstream.

## (Some) Features
- **Shared clipboard**: copy and paste between your phone and your computer (or any other device).
- **Notification sync**: Read and reply to your Android notifications from the desktop.
- **Share files and URLs** instantly from one device to another.
- **Multimedia remote control**: Use your phone as a remote for Linux media players.
- **Virtual touchpad**: Use your phone screen as your computer's touchpad and keyboard.

All this without wires, over the already existing Wi-Fi network, and using TLS encryption.

## About this app

This is a native Android port of the KDE Connect Qt app. You will find a more complete readme about KDE Connect [here](https://invent.kde.org/network/kdeconnect-kde/).

## How to install this app

You can install this app from the [Play Store](https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp) as well as [F-Droid](https://f-droid.org/repository/browse/?fdid=org.kde.kdeconnect_tp). Note you will also need to install the [desktop app](https://invent.kde.org/network/kdeconnect-kde) for it to work.

## Contributing

A lot of useful information, including how to get started working on KDE Connect and how to connect with the current developers, is on our [KDE Community Wiki page](https://community.kde.org/KDEConnect)

For bug reporting, please use [KDE's Bugzilla](https://bugs.kde.org). Please do not use the issue tracker in GitLab since we want to keep everything in one place.

To contribute patches, use [KDE Connect's Gitlab](https://invent.kde.org/network/kdeconnect-android/).
On Gitlab (as well as on our [old Phabricator](https://phabricator.kde.org/tag/kde_connect/)) you can find a task list with stuff to do and links to other relevant resources.
It is a good idea to also subscribe to the [KDE Connect mailing list](https://mail.kde.org/mailman/listinfo/kdeconnect).

Please know that all translations for all KDE apps are handled by the [localization team](https://l10n.kde.org/). If you would like to submit a translation, that should be done by working with the proper team for that language.

## License
[GNU GPL v2](https://www.gnu.org/licenses/gpl-2.0.html) and [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html)

If you are reading this from GitHub, you should know that this is just a mirror of the [KDE Project repo](https://invent.kde.org/network/kdeconnect-android/).
