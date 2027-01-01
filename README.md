<p align="center">
  <a href="https://enzim.dev/phone">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <img src="assets/logo-light.png" alt="enzimOS" width="420">
    </picture>
  </a>
</p>

<p align="center">
  <b>enzimOS on phones: Arch Linux and a native Wayland shell on top of LineageOS, built in Rust with enzUI.</b>
</p>

<p align="center">
  <a href="https://enzim.dev/phone"><img alt="Website" src="https://img.shields.io/badge/website-enzim.dev%2Fphone-1f2328?style=flat-square"></a>
  <a href="https://github.com/enz1m/enzimos-mobile-installer/blob/main/docs/INSTALL.md"><img alt="Install guide" src="https://img.shields.io/badge/install-guide-2563eb?style=flat-square"></a>
  <a href="https://github.com/enz1m/enzimos-mobile-arch-release/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/enz1m/enzimos-mobile-arch-release?style=flat-square&label=release&color=1f2328"></a>
  <img alt="Status: developer pre-alpha" src="https://img.shields.io/badge/status-pre--alpha-d97706?style=flat-square">
</p>

<p align="center">
  <img src="assets/screenshots/hero.webp" alt="Lock screen, Home, Control Center, Chats in the light theme, and Home with an aurora wallpaper" width="100%">
</p>

<p align="center">
  Runs on any phone with a LineageOS 22, 23 or 24 build (Android 15–17). <a href="https://wiki.lineageos.org/devices/">Find your phone on LineageOS</a>.
</p>

## About

enzimOS Mobile turns a rooted LineageOS phone into a Linux phone without giving up its hardware. Android stays underneath and keeps what it is good at: the modem, calls, the camera, the fingerprint sensor, sleep and the vendor GPU drivers. Everything you see is a native Wayland session: an Arch Linux ARM system with the enzimOS phone shell and the same Rust apps as [enzimOS on the desktop](https://github.com/enz1m/enzimOS), adapted to a phone screen.

Because the hardware runs on its own drivers, it works the way it does on Android, without waiting for mainline Linux support for each phone. That is also why there is no device list of its own: if LineageOS 22, 23 or 24 runs on a phone, enzimOS Mobile installs on top of it.

> [!WARNING]
> enzimOS Mobile is a **developer pre-alpha**. So far it has been tested on two phones: Xiaomi Mi 10T Pro (Snapdragon 865, Adreno 650) and Pixel 6 Pro (Tensor, Mali-G78). Back up the phone first.

## Screenshots

<table>
  <tr>
    <td width="25%" valign="top"><img src="assets/screenshots/lock.webp" alt="Lock screen with clock, weather and a notification"><br><sub><b>Lock screen</b> · weather, battery and notifications</sub></td>
    <td width="25%" valign="top"><img src="assets/screenshots/home.webp" alt="Home screen with weather widget, apps and dock"><br><sub><b>Home</b> · widgets, a free grid and the dock</sub></td>
    <td width="25%" valign="top"><img src="assets/screenshots/control-center.webp" alt="Control Center with toggles, sliders and notifications"><br><sub><b>Control Center</b> · toggles, sliders, notifications</sub></td>
    <td width="25%" valign="top"><img src="assets/screenshots/library.webp" alt="App Library with suggestions and every app"><br><sub><b>App Library</b> · suggestions and search</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/screenshots/chats.webp" alt="Chats with SMS conversations"><br><sub><b>Chats</b> · SMS with Signal, Matrix and WhatsApp</sub></td>
    <td valign="top"><img src="assets/screenshots/conversation.webp" alt="A text conversation"><br><sub><b>Conversation</b> · texts on your SIM</sub></td>
    <td valign="top"><img src="assets/screenshots/phone.webp" alt="Phone app with recent calls"><br><sub><b>Phone</b> · recents, contacts, keypad</sub></td>
    <td valign="top"><img src="assets/screenshots/settings.webp" alt="Settings app"><br><sub><b>Settings</b> · one place for the phone and Linux</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/screenshots/browser.webp" alt="Browser showing a Wikipedia article"><br><sub><b>Browser</b> · WPE WebKit, GPU-drawn</sub></td>
    <td valign="top"><img src="assets/screenshots/files.webp" alt="Files app on the home folder"><br><sub><b>Files</b> · home folders shared with Android</sub></td>
    <td valign="top"><img src="assets/screenshots/task-manager.webp" alt="Task Manager showing CPU usage"><br><sub><b>Task Manager</b> · processes and performance</sub></td>
    <td valign="top"><img src="assets/screenshots/android-app.webp" alt="An Android app, Calculator, running in the shell"><br><sub><b>Android apps</b> · run next to Linux apps</sub></td>
  </tr>
  <tr>
    <td valign="top"><img src="assets/screenshots/light-home.webp" alt="Home in the light theme with a sunset wallpaper"><br><sub><b>Light theme</b> · accent from the wallpaper</sub></td>
    <td valign="top"><img src="assets/screenshots/light-control-center.webp" alt="Control Center in the light theme"><br><sub><b>Glass materials</b> · in light and dark</sub></td>
    <td valign="top"><img src="assets/screenshots/wallpaper.webp" alt="Wallpaper picker"><br><sub><b>Wallpapers</b> · light and dark pairs</sub></td>
    <td valign="top"><img src="assets/screenshots/switcher.webp" alt="App switcher with open apps"><br><sub><b>Switcher</b> · gesture navigation</sub></td>
  </tr>
</table>

## What works

<table>
  <tr>
    <td width="50%" valign="top"><b>Calls and texts</b><br>Calls, SMS and MMS on your SIM and carrier, dual SIM, VoLTE and Wi-Fi calling, mobile data. Other Linux apps can send texts, read contacts or place calls too, once you allow it in a prompt.</td>
    <td width="50%" valign="top"><b>The phone's own hardware</b><br>Camera, fingerprint unlock, Bluetooth audio, location, torch and haptics, auto brightness. Deep sleep with instant wake, and alarms that ring while asleep.</td>
  </tr>
  <tr>
    <td valign="top"><b>GPU everywhere</b><br>The shell and apps draw with Vulkan: Mesa's Turnip on Adreno, and on Mali MaliSX2 or the phone's own driver through Venus. Video decodes in hardware, so the browser plays YouTube up to 4K60.</td>
    <td valign="top"><b>Desktop apps with phone layouts</b><br>Chats, Mail, Photos, Music, Videos, Browser, Files, Terminal and more are the enzimOS desktop apps. Plug into a monitor and they switch back to their desktop layout.</td>
  </tr>
  <tr>
    <td valign="top"><b>Linux and Android apps together</b><br>Flathub apps install from Store, and GTK and Qt apps run as well. Android apps open as windows in the same shell, and Android notifications show up in Control Center.</td>
    <td valign="top"><b>Signed updates over the air</b><br>enzUI, its apps, the GPU drivers and the Android app are packages in a signed pacman repository. Settings → System update installs them with the Arch Linux updates.</td>
  </tr>
  <tr>
    <td valign="top"><b>Yours to style</b><br>Light or dark, an accent colour or one taken from the wallpaper, glass materials, corners, a framed or edge-to-edge Home. Set it once and it applies to the shell and every enzUI app.</td>
    <td valign="top"><b>Desktop mode</b><br>On a DisplayLink dock the phone runs the full enzimOS desktop on the monitor, with the phone's apps, Linux and Android, as its windows and the phone's screen as a touchpad.</td>
  </tr>
</table>

## How it works

```
 Android (LineageOS)                                 Arch Linux ARM (chroot)
┌──────────────────────────────────────┐            ┌──────────────────────────────────────────┐
│ enzimOS app (priv-app, home activity)│  Wayland   │ phone-shell   Home, lock screen, Control │
│  Rust / Smithay compositor, GLES     │<---------->│               Center, keyboard, Settings,│
│  Java: telephony, SMS, notifications,│            │               Phone, Clock               │
│  Wi-Fi, Bluetooth, audio, alarms …   │<- bridge ->│ enzim-phoned  texts, calls, contacts and │
│                                      │            │               SIMs for apps over D-Bus   │
│ Vendor Vulkan driver <-- Venus ------+------------│ enzim apps, Flatpak, GTK, Qt apps        │
└──────────────────────────────────────┘            └──────────────────────────────────────────┘
 Magisk module: roles, SELinux rules (enforcing), boot service
```

- **The Android app** ([enzimos-mobile-host](https://github.com/enz1m/enzimos-mobile-host)) is the phone's home activity. Its Rust compositor, built on Smithay, draws every Wayland window, animates the shell and routes touch and gestures. Its Java side talks to Android: calls, SMS, notifications, settings and alarms.
- **The shell** ([enzimos-mobile-shell](https://github.com/enz1m/enzimos-mobile-shell)) is the system UI, an enzUI app with several windows: Home, the bars, App Library, Control Center, keyboard and switcher. The same binary runs Settings, Phone and Clock. Next to it, **enzim-phoned** gives Linux apps the phone over D-Bus, with a permission prompt for each app.
- **The apps** are the enzimOS desktop apps on their `enzimos-mobile` branches. They run as an ordinary user, and the framework picks the phone layout on a narrow screen.
- **Graphics.** On Adreno, apps draw with Mesa's Turnip on the phone's KGSL driver. On Mali, they draw with MaliSX2 or reach Android's own Vulkan driver through Venus ([enzim-virglrenderer](https://github.com/enz1m/enzim-virglrenderer/tree/enzimos-mobile)). Buffers are shared with the compositor without copies.

## Install

On a phone with LineageOS 22, 23 or 24, with USB debugging and *Rooted debugging* on in Developer options:

```sh
git clone https://github.com/enz1m/enzimos-mobile-installer
cd enzimos-mobile-installer
./installer/install.sh all
```

The installer checks the phone before changing anything, roots it with Magisk from its own boot image, sets up Arch Linux ARM, picks a GPU driver that passes a real test, and installs enzimOS from the signed repository. It takes about 30 minutes and can be run again to continue. The full guide, including requirements and how to remove it, is in [INSTALL.md](https://github.com/enz1m/enzimos-mobile-installer/blob/main/docs/INSTALL.md).

## Apps

The enzimOS apps with their phone layouts. Each links to its `enzimos-mobile` branch.

<table>
  <tr>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/enzim-browser/tree/enzimos-mobile"><img src="assets/icons/browser.png" width="56" alt=""><br><b>Browser</b></a><br><sub>WPE WebKit, GPU canvas and video</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/files/tree/enzimos-mobile"><img src="assets/icons/files.png" width="56" alt=""><br><b>Files</b></a><br><sub>Home folders shared with Android</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/mail/tree/enzimos-mobile"><img src="assets/icons/mail.png" width="56" alt=""><br><b>Mail</b></a><br><sub>IMAP and SMTP mail</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/messages/tree/enzimos-mobile"><img src="assets/icons/messages.png" width="56" alt=""><br><b>Chats</b></a><br><sub>SMS, Signal, Matrix and WhatsApp</sub></td>
    <td align="center" valign="top" width="20%"><a href="https://github.com/enz1m/music/tree/enzimos-mobile"><img src="assets/icons/music.png" width="56" alt=""><br><b>Music</b></a><br><sub>Music, podcasts, radio and Spotify</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><a href="https://github.com/enz1m/photos/tree/enzimos-mobile"><img src="assets/icons/photos.png" width="56" alt=""><br><b>Photos</b></a><br><sub>Library, albums and editing</sub></td>
    <td align="center" valign="top"><a href="https://github.com/enz1m/video/tree/enzimos-mobile"><img src="assets/icons/video.png" width="56" alt=""><br><b>Videos</b></a><br><sub>Local files, Plex, Jellyfin and Emby</sub></td>
    <td align="center" valign="top"><a href="https://github.com/enz1m/reader/tree/enzimos-mobile"><img src="assets/icons/reader.png" width="56" alt=""><br><b>Reader</b></a><br><sub>PDF, EPUB and comic books</sub></td>
    <td align="center" valign="top"><a href="https://github.com/enz1m/calendar/tree/enzimos-mobile"><img src="assets/icons/calendar.png" width="56" alt=""><br><b>Calendar</b></a><br><sub>Local and CalDAV calendars</sub></td>
    <td align="center" valign="top"><a href="https://github.com/enz1m/terminal/tree/enzimos-mobile"><img src="assets/icons/terminal.png" width="56" alt=""><br><b>Terminal</b></a><br><sub>pacman, and sudo asks on screen</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><a href="https://github.com/enz1m/text/tree/enzimos-mobile"><img src="assets/icons/text.png" width="56" alt=""><br><b>Text</b></a><br><sub>Text and code editor</sub></td>
    <td align="center" valign="top"><a href="https://github.com/enz1m/store/tree/enzimos-mobile"><img src="assets/icons/store.png" width="56" alt=""><br><b>Store</b></a><br><sub>Flatpak apps from Flathub</sub></td>
    <td align="center" valign="top"><a href="https://github.com/enz1m/task-manager/tree/enzimos-mobile"><img src="assets/icons/taskmanager.png" width="56" alt=""><br><b>Task Manager</b></a><br><sub>Processes and performance</sub></td>
    <td align="center" valign="top"><a href="https://github.com/enz1m/calculator/tree/enzimos-mobile"><img src="assets/icons/calculator.png" width="56" alt=""><br><b>Calculator</b></a><br><sub>Scientific, units and history</sub></td>
    <td align="center" valign="top"><a href="https://github.com/enz1m/remote/tree/enzimos-mobile"><img src="assets/icons/remote.png" width="56" alt=""><br><b>Remote</b></a><br><sub>VNC, RDP, SPICE and Moonlight</sub></td>
  </tr>
</table>

Phone, Clock and Settings are part of the shell.

## Parts

Each part lives in its own repository. The phone's changes to shared repositories are on their `enzimos-mobile` branch.

### Phone OS

| Repository | Branch | What it is |
|:---|:---|:---|
| [enzimos-mobile-installer](https://github.com/enz1m/enzimos-mobile-installer) | [`main`](https://github.com/enz1m/enzimos-mobile-installer/tree/main) | Installs enzimOS on a phone. Also the workspace that builds everything: `workspace.tsv` pins every other repo, and `tools/` builds, deploys and releases. |
| [enzimos-mobile-shell](https://github.com/enz1m/enzimos-mobile-shell) | [`main`](https://github.com/enz1m/enzimos-mobile-shell/tree/main) | The phone UI: Home, lock screen, Control Center, keyboard, Settings, Phone and Clock, plus enzim-phoned. |
| [enzimos-mobile-host](https://github.com/enz1m/enzimos-mobile-host) | [`main`](https://github.com/enz1m/enzimos-mobile-host/tree/main) | The Android side: the Smithay compositor app, the Magisk module and App Link for Android apps. |
| [enzimos-shell](https://github.com/enz1m/enzimos-shell) | [`enzimos-mobile`](https://github.com/enz1m/enzimos-shell/tree/enzimos-mobile) | The enzimOS desktop shell, for desktop mode on a monitor. |

### Framework and engines

| Repository | Branch | What it is |
|:---|:---|:---|
| [enzui](https://github.com/enz1m/enzui) | [`enzimos-mobile`](https://github.com/enz1m/enzui/tree/enzimos-mobile) | **enzUI**, the Rust GUI framework. Adds phone layouts, touch-sized controls and the shared phone theme. |
| [enzim-iced](https://github.com/enz1m/enzim-iced)<br><sub>fork of <a href="https://github.com/iced-rs/iced">iced-rs/iced</a></sub> | [`enzimos-mobile`](https://github.com/enz1m/enzim-iced/tree/enzimos-mobile) | Rendering and input for enzUI. Adds touch scrolling and flings, on-screen keyboard handling and blurred glass materials. |
| [enzim-smithay](https://github.com/enz1m/enzim-smithay)<br><sub>fork of <a href="https://github.com/Smithay/smithay">Smithay/smithay</a></sub> | [`enzimos-mobile`](https://github.com/enz1m/enzim-smithay/tree/enzimos-mobile) | Wayland compositor building blocks for the Android app. |
| [enzim-virglrenderer](https://github.com/enz1m/enzim-virglrenderer)<br><sub>fork of <a href="https://gitlab.freedesktop.org/virgl/virglrenderer">virgl/virglrenderer</a></sub> | [`enzimos-mobile`](https://github.com/enz1m/enzim-virglrenderer/tree/enzimos-mobile) | The Venus server: Linux apps on Android's own Vulkan drivers. |
| [enzim-webkit](https://github.com/enz1m/enzim-webkit)<br><sub>fork of <a href="https://github.com/WebKit/WebKit">WebKit/WebKit</a></sub> | [`v0.1.9`](https://github.com/enz1m/enzim-webkit/tree/v0.1.9) | WPE WebKit for Browser, cross-built for the phone at this tag. Draws canvases with the GPU. |
| [enzim-webkit-rs](https://github.com/enz1m/enzim-webkit-rs) | [`enzimos-mobile`](https://github.com/enz1m/enzim-webkit-rs/tree/enzimos-mobile) | Rust API and enzUI widget for enzim-webkit. |

### Distribution

| Repository | What it is |
|:---|:---|
| [enzimos-mobile-arch-release](https://github.com/enz1m/enzimos-mobile-arch-release) | The signed pacman channel. Each [release](https://github.com/enz1m/enzimos-mobile-arch-release/releases) is an update that phones install from Settings. |
| [enzimos-mobile-flatpak-repo](https://github.com/enz1m/enzimos-mobile-flatpak-repo) | The Flatpak channel, including the Turnip GL extension for Flathub apps. |

## Build from source

```sh
mkdir -p ~/enzim_mobile/os
git clone https://github.com/enz1m/enzimos-mobile-installer ~/enzim_mobile/os/enzimos-mobile-installer
~/enzim_mobile/os/enzimos-mobile-installer/tools/workspace.sh
```

`workspace.sh` checks out every repository side by side at its pinned commit. The build scripts then use those checkouts, so a change in enzUI or iced reaches the shell and the apps on their next build. Every repository also builds on its own. The toolchain and the build, deploy and test loop are in [DEVELOPMENT.md](https://github.com/enz1m/enzimos-mobile-installer/blob/main/docs/DEVELOPMENT.md).

## Get involved

- **Report a bug:** open an issue in the repository for that part (see [Parts](#parts)).
- **What's new:** [CHANGELOG.md](https://github.com/enz1m/enzimos-mobile-installer/blob/main/docs/CHANGELOG.md).
- **enzimOS on the desktop:** [enzimOS](https://github.com/enz1m/enzimOS).

## Community

Questions, ideas or something to show? Join the [enzimOS forum](https://forum.enzim.dev).

## Contact

[hello@enzim.dev](mailto:hello@enzim.dev)

## License

Each repository has its own license. See the `LICENSE` file in that repository.
