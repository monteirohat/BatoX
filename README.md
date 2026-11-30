<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/batox-logo-dark.svg">
    <img src="docs/assets/batox-logo.svg" alt="BatoX" width="220">
  </picture>
</p>

<p align="center">
  <strong>A web app and REST API to manage your Batocera console from any browser on your network.</strong>
</p>

<p align="center">
  <a href="https://github.com/monteirohat/batox/actions/workflows/ci.yml"><img src="https://github.com/monteirohat/batox/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/monteirohat/batox/releases"><img src="https://img.shields.io/github/v/release/monteirohat/batox?include_prereleases&sort=semver" alt="Release"></a>
  <a href="go.mod"><img src="https://img.shields.io/github/go-mod/go-version/monteirohat/batox" alt="Go version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/monteirohat/batox" alt="License"></a>
</p>

---

BatoX runs as a small service on your [Batocera](https://batocera.org) machine and serves a
management page at `http://batocera.local:8080`. From your phone or laptop you can upload games
and music, browse your library, tweak EmulationStation and Batocera settings, install themes and
keep an eye on the hardware, without pulling the SD card or opening a network share.

It is a single self-contained binary: the web app is embedded, the catalog uses a pure-Go SQLite
driver, and there are no runtime dependencies to install on the console. The easiest way to get it
there is the **[BatoX Installer](https://github.com/monteirohat/BatoX_Installer)**, a desktop app that installs and updates BatoX in a few
clicks, no terminal needed. On a phone, the **BatoX app**, on the
[App Store](https://apps.apple.com/app/id6839734943) and
[Google Play](https://play.google.com/store/apps/details?id=br.com.algore.batox), installs it too
and has every screen of the web app.

<p align="center">
  <img src="docs/assets/screenshots/dashboard.png" alt="BatoX dashboard" width="900">
</p>

## Features

- **Dashboard** with the board model, Batocera version, temperature, memory, storage and uptime,
  plus reboot and shutdown.
- **Now playing**: the game being played, with its cover and for how long, and shortcuts to send a
  message, see its details or close it.
- **Game library** with a per-system filter, search, deletion and a sync that detects new, moved,
  renamed, duplicated and removed ROMs.
- **Game details** for every game: the description, artwork, video, manual, developer, rating,
  play count and the rest of what EmulationStation scraped into `gamelist.xml`, plus the file
  data.
- **Play on the console** from the games list, switching from the game being played when needed.
- **Consoles**: every system Batocera can emulate, with the theme's logo, manufacturer, release
  year, type and the games you have, filtered by type and searchable.
- **BIOS**: the files each system needs, from Batocera's own list (the one of EmulationStation's
  Missing BIOS Check), with a check on those in place. Drop BIOS files of any system, under any
  name: BatoX recognizes them by their content and puts them where Batocera looks.
- **Library**: download games from your own library, at an address only you know (a GitHub
  repository, a NAS or a web server): browse them with their covers, pick some, and they land on
  the console with their cover and details. See [how to make a library](docs/library.md): scripts
  find covers and details for your ROMs, or copy a console's games into one.
- **Game uploads** of many files at once, with progress bars. Accepted extensions come straight
  from Batocera's own `es_systems.cfg`, so BatoX accepts exactly what EmulationStation can list.
- **Background music** for EmulationStation: upload to the main folder or to a per-system folder,
  preview tracks in the browser, and delete them.
- **Recordings** of the screen, for your videos: start and stop recording from the browser (quality,
  game sound or microphone, every screen), see where the files are on the network, and watch,
  download or delete them. Recordings made with Batocera's hotkey show up too.
- **EmulationStation controls**: reload game lists, restart, stop and start, edit
  `es_settings.cfg`, install themes from a ZIP, and read or clear the log.
- **Timer**: limit play time with a countdown in a corner of the TV; at zero, BatoX closes the game
  or turns the console off.
- **Messages to the console**: send a message to the TV screen ("Dinner is ready!"), drawn on top
  of the game too, with a choice of position, duration and title. Uses the
  [BatoX Apps](https://github.com/monteirohat/batox-apps) overlay, built into BatoX.
- **Video**: with two screens (a small panel and a TV, say), choose the one that shows
  EmulationStation and the games, and turn the other one off or keep it as a second screen. The
  change applies when the console restarts, from the same screen.
- **Audio**: choose where the sound comes out (each HDMI output shown by the name of the screen
  plugged into it, the headphone jack, USB or Bluetooth), right away, with a test sound and a
  warning when the sound isn't on the screen the games are on.
- **Extensions**: add features from the official
  [catalog](https://github.com/monteirohat/batox-extensions), such as an AirPlay receiver: install
  them with a click, turn them on and off, change their settings, read their log, update and
  remove them. BatoX checks every package before installing it and keeps the extensions running.
- **Batocera settings**: every `batocera.conf` key grouped by category, with descriptions and
  search, each with the control that suits it: On/Off switches, lists of choices (with
  EmulationStation's names for emulator options, and the shader sets and decorations installed),
  sliders, numbers and time zone suggestions.
- **Batocera update**: the version available for this console's board and update channel, a
  download that resumes where it stopped when the connection drops (and after a restart), checked
  before Batocera installs it.
- **About**: the version and its release notes, **Report a problem** (a new GitHub issue with the
  version and the browser filled in), the project's other parts and how to support it.
- **REST API** for everything above, protected by a token. See the [API reference](docs/api.md).
- Works on **Raspberry Pi (arm64)** and **x86_64 PCs** running Batocera v38 or newer.

| Games | Game details |
|---|---|
| ![Games](docs/assets/screenshots/games.png) | ![Game details](docs/assets/screenshots/game-details.png) |

| Music | Batocera settings |
|---|---|
| ![Music](docs/assets/screenshots/music.png) | ![Batocera settings](docs/assets/screenshots/batocera-settings.png) |

## Quick start

You need a Batocera v38+ machine on your network with SSH enabled (it is on by default). The SSH
user is `root` and the default password is `linux`.

### Option 1: BatoX Installer (recommended)

The **[BatoX Installer](https://github.com/monteirohat/BatoX_Installer)** is a desktop app for Windows, macOS and Linux, in the style of
balenaEtcher. It downloads the BatoX release you choose from GitHub, checks your console, installs
or updates BatoX over SSH, and shows you the address and the API token at the end.

<p align="center">
  <a href="https://github.com/monteirohat/BatoX_Installer"><img src="docs/assets/screenshots/installer.png" alt="BatoX Installer" width="720"></a>
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9pdjnh3mn0tv"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>
</p>

1. On Windows, get [BatoX Install from the Microsoft Store](https://apps.microsoft.com/detail/9pdjnh3mn0tv). For macOS and Linux (or
   Windows without the Store), download it from the
   [BatoX Installer releases](https://github.com/monteirohat/BatoX_Installer/releases/latest).
2. Pick a version (the latest is selected), enter `batocera.local` or the console's IP address,
   and click **Check console**.
3. Click **Install**. Use the same app later to update to a new version.

### Option 2: the BatoX app, from your phone

<p align="center">
  <a href="https://apps.apple.com/app/id6839734943"><img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" alt="Download on the App Store" height="54" vspace="13"></a>
  <a href="https://play.google.com/store/apps/details?id=br.com.algore.batox"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="80"></a>
</p>

The **[BatoX app](https://github.com/monteirohat/batox-mobile)** for iPhone and Android installs
and updates BatoX over SSH like the installer, from the phone, on the same network as the console.
Choose **Install BatoX on a console**, enter `batocera.local` or the console's IP address and the
SSH login, and pick a version. The app then keeps the token and has every screen of the web app.

### Option 3: install a release by hand

Download `batox-linux-arm64` (Raspberry Pi) or `batox-linux-amd64` (PC) and the `batox` service
script from the [latest release](https://github.com/monteirohat/batox/releases), then run:

```bash
HOST=batocera.local
ARCH=arm64   # or amd64

ssh root@$HOST "mkdir -p /userdata/system/batox /userdata/system/services"
scp batox-linux-$ARCH root@$HOST:/userdata/system/batox/batox
scp batox root@$HOST:/userdata/system/services/batox
ssh root@$HOST "chmod +x /userdata/system/batox/batox /userdata/system/services/batox \
  && batocera-services enable batox && batocera-services start batox \
  && sleep 2 && cat /userdata/system/batox/token"
```

### Option 4: build from source

Requires Go 1.24+ and `make`:

```bash
git clone https://github.com/monteirohat/batox.git
cd batox
ssh-copy-id root@batocera.local   # optional: avoids typing the password on every deploy
make deploy                       # BATOCERA_HOST=192.168.1.50 make deploy to use an IP
                                  # BATOX_ARCH=amd64 make deploy for a PC
```

`make deploy` builds the binary, installs the service, starts it, checks the API and prints the
token.

### Open the web app

Go to **http://batocera.local:8080**. On the first visit, open the **Access** screen, paste the
token and click **Save and test**. The token is stored only in that browser.

The BatoX Installer and the BatoX app show the token at the end; with the other options, read
it with `ssh root@batocera.local cat /userdata/system/batox/token`.

See the [installation guide](docs/installation.md) for SSH setup, upgrades, uninstalling and
troubleshooting.

## Documentation

| Guide | What it covers |
|---|---|
| [BatoX Installer](https://github.com/monteirohat/BatoX_Installer) | Desktop app that installs and updates BatoX for you |
| [Installation](docs/installation.md) | SSH access, installing, upgrading (including from MyMine), uninstalling, troubleshooting |
| [Configuration](docs/configuration.md) | `config.json` options, environment variables, file locations |
| [API reference](docs/api.md) | Authentication, error format and every endpoint |
| [Game library](docs/library.md) | How to lay out and index your own library for the Library screen |
| [Development](docs/development.md) | Project layout, dev mode, tests, frontend architecture, releases |

A [Postman collection](postman_collection.json) with every endpoint is included.

## Updating

Open the [BatoX Installer](https://github.com/monteirohat/BatoX_Installer), choose the new version and click **Update**, or run
`make deploy` again from a clone of this repository. Both keep your token, settings and game
catalog.

## Upgrading from MyMine

BatoX was previously called MyMine. The [BatoX Installer](https://github.com/monteirohat/BatoX_Installer) and `make deploy` (or
`./scripts/deploy.sh deploy`) both detect an existing MyMine install, stop and remove the old
service, and move its data to `/userdata/system/batox`, keeping your token and game catalog. The web app also carries over the
token saved in your browser. See [Installation](docs/installation.md#upgrading-from-mymine).

## Security

BatoX is meant for your **home network**. It runs as `root` on the console (as every Batocera
service does) and can delete files, change settings and power the machine off, so:

- every API route except `/api/v1/ping` and `/api/v1/about` requires the token;
- uploads are validated against path traversal and "zip slip", and are written straight to disk;
- there is no endpoint that runs arbitrary commands.

Do not expose port 8080 to the internet. See [SECURITY.md](SECURITY.md) for details and how to
report a vulnerability.

## Roadmap

- Interface translations, with a language switch
- Scraped media (box art) in the game library
- Save-state and screenshot browsing
- Per-game settings editor

Ideas and pull requests are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Related projects

- **[BatoX Installer](https://github.com/monteirohat/BatoX_Installer)**: the desktop app that installs and updates BatoX on a Batocera
  console (Electron, React and TypeScript).
- **[BatoX app](https://github.com/monteirohat/batox-mobile)**: BatoX for iPhone and Android, on the
  [App Store](https://apps.apple.com/app/id6839734943) and
  [Google Play](https://play.google.com/store/apps/details?id=br.com.algore.batox); it installs
  BatoX on a console and has every screen of the web app (Expo and React Native).

## Support the project

BatoX is free and will stay free. If it is useful to you and you want to support the project, any
amount helps.

<p>
  <a href="#support-the-project"><img src="https://img.shields.io/badge/Donate-PIX-32BCAD?style=for-the-badge&logo=pix&logoColor=white" alt="Donate with PIX"></a>
  <a href="https://ko-fi.com/monteirohat"><img src="https://img.shields.io/badge/Donate-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" alt="Donate with Ko-fi"></a>
  <a href="https://revolut.me/andrludegv"><img src="https://img.shields.io/badge/Donate-Revolut-0666EB?style=for-the-badge&logo=revolut&logoColor=white" alt="Donate with Revolut"></a>
  <a href="https://www.paypal.me/AMonteiro818"><img src="https://img.shields.io/badge/Donate-PayPal-003087?style=for-the-badge&logo=paypal&logoColor=white" alt="Donate with PayPal"></a>
</p>

- **PIX**, from Brazil: use this random key in the app of your bank.

  ```
  abf3de6b-bad4-4225-8667-c941ebd31039
  ```

- **Ko-fi**, from anywhere: open [ko-fi.com/monteirohat](https://ko-fi.com/monteirohat) and
  choose the amount.

- **Revolut**, from anywhere: open [revolut.me/andrludegv](https://revolut.me/andrludegv), or send
  to the tag **@andrludegv** in the app.

- **PayPal**, from anywhere: open [paypal.me/AMonteiro818](https://www.paypal.me/AMonteiro818) and
  choose the amount.

## License

[MIT](LICENSE)

BatoX is an independent project. It is not affiliated with or endorsed by the Batocera project.
Batocera is a trademark of its respective owners.
