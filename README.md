# Frost Launcher Lite (Shizuku)

**A home launcher with a built-in app freezer. Save battery and RAM.**

> ⚠️ **SHIZUKU REQUIRED** for freezing. No root needed. Without
> Shizuku running, Frost still works as a normal launcher, but
> freeze actions will fail.

> [!WARNING]
> **After a restart, Shizuku stops.** Start Shizuku again and the
> freeze list refreezes automatically. If you want permanent
> freezing that survives reboots, use the
> [Root edition](https://github.com/sys418/Frost-Launcher-Lite)
> instead.

Heavy apps live frozen on your home screen and in the app drawer.
Tap one and it unfreezes and opens. Turn the screen off and the
freeze list freezes again automatically.

Frozen apps are fully stopped: they use no RAM, cannot sync, and
cannot hold wake locks in the background. Battery and memory stay
free for the apps you actually use.

This is the Shizuku edition. It installs side by side with the
Root edition (different package), so you can keep both.

## Screenshots

<img src="screenshot-01-home.png" width="220" alt="Home"> <img src="screenshot-02-drawer.png" width="220" alt="Drawer"> <img src="screenshot-03-settings.png" width="220" alt="Settings"> <img src="screenshot-04-more.png" width="220" alt="More">

## Features

- **Freeze from the launcher** — user apps and system apps can join
  the freeze list. Frozen apps stay visible with a snow badge.
  One tap unfreezes and opens them. Freeze All refreezes everything.
- **Auto-freeze** — when the screen turns off (with optional delay)
  or when you tap Home, with exceptions for charging, apps with
  notifications, and the foreground app. After a reboot, the freeze
  list refreezes as soon as Shizuku is started again.
- **Fast drawer** — full-screen drawer with All / Frozen / Active
  tabs, cached icons, and search that ranks exact names first and
  tolerates typos. The drawer always opens clean from the top.
- **A real launcher** — folders, up to 5 home pages, editable dock,
  widgets, icon packs, notification dots, gestures, and backup and
  restore of your layout.
- **Light** — no ads, no analytics, no internet permission, bounded
  icon cache released in the background.
- **Safe by design** — protected system packages (SystemUI,
  Settings, phone, Shizuku itself, your current home app, and
  similar) can never be frozen.

## Good to know

- Freezing pauses while Shizuku is not running or Frost is not
  allowed in Shizuku; the launcher itself keeps working.
- Frozen apps cannot run in the background: no notifications, no
  widgets, no alarms from them until they are unfrozen.
- Freezing other system apps can break features that depend on
  them. Freeze in small batches and test.
- Apps you open every few minutes are better left unfrozen,
  because reopening a frozen app is a cold start.

## Requirements

- Android 9 or newer
- Shizuku installed, running, and Frost allowed in Shizuku

## Download

Get the latest APK from the
[Releases](../../releases/latest) page.

## Credits

Made by **GuanYin** — https://www.guanyinlite.my.id

- Rust — native engine
- Shizuku API by Rikka


<a href="https://guanyinlite.my.id/donate.html"><img src="https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F_Donate-Support_the_project-ff3b30?style=for-the-badge" alt="Donate"></a>
