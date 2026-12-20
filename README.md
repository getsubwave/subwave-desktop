# SUB/WAVE desktop

The desktop player for [SUB/WAVE](https://www.getsubwave.com), the internet radio
station with an AI DJ. It runs on macOS, Windows and Linux.

**[Download the latest release](https://github.com/getsubwave/subwave-desktop/releases/latest)**

> [!IMPORTANT]
> **This repository now only hosts the releases.** Since 0.13.0 the app is a new
> player built in a private repository, and its source code is not published.
> The code in this repository is the **legacy** Zig / Native SDK player, which
> shipped up to [v0.12.0](https://github.com/getsubwave/subwave-desktop/releases/tag/v0.12.0).
> It is no longer maintained and won't get fixes. See [Legacy code](#legacy-code) below.

| | |
| --- | --- |
| ![The LIVE stage, light](docs/images/live-light.png) | ![The booth beside the stage, dark](docs/images/booth-dark.png) |

## What it does

- **LIVE**: the cover, the track with its BPM, key and moods, the host on the mic,
  what is up next, and synced lyrics when the station has them.
- **The dial**: Shows, Timeline, Booth and Request, opened beside the stage.
- **Stations**: recents and the getsubwave.com directory with each station's live
  status. You can also add a station by its address. Private stations ask for their
  password.
- **The Studio**: run your own station from the app, with the desk, library, mixes,
  host, on-air queue and station controls. You can pair with a station or sign in to
  one. It's free for 7 days, then needs a
  [Studio licence](https://licence.getsubwave.com). Listening is always free.
- **A station of your own**: install and run a whole station on this computer, or
  have SUB/WAVE host one for you.
- **Around the app**: a mini player, a tray menu, track notifications, a sleep
  timer, station themes in light and dark, and updates that install themselves.

## Install

Every [release](https://github.com/getsubwave/subwave-desktop/releases/latest) has
these files:

| System | File |
| --- | --- |
| macOS 14+, Apple silicon and Intel | `SUBWAVE-<version>.dmg`. It's signed and notarized: open it and drag SUB/WAVE to Applications. |
| Windows 10 (1809+) and 11, x64 | `SUBWAVE-<version>-windows-x86_64-setup.exe` installs for your user, with no admin rights needed. The `.zip` version runs from any folder. The installer is not code-signed yet, so SmartScreen may ask you to confirm (More info → Run anyway). |
| Debian 13+, Ubuntu 24.04+, Mint, Pop!_OS | `sudo apt install ./SUBWAVE-<version>-amd64.deb` |
| Fedora 40+ | `sudo dnf install ./SUBWAVE-<version>-x86_64.rpm` |
| openSUSE Tumbleweed | `sudo zypper install --allow-unsigned-rpm ./SUBWAVE-<version>-x86_64.rpm` |
| Arch and others | `SUBWAVE-<version>-x86_64.AppImage`: `chmod +x` it and run it. It needs GTK 4.14+, WebKitGTK 6.0 and ALSA. You can also unpack `-linux-x86_64.tar.gz` and run `SUBWAVE`. |

The Linux builds are x86_64 only and need GTK 4.14 or newer, which rules out
Ubuntu 22.04 and Debian 12. `SHA256SUMS-linux.txt` and `SHA256SUMS-windows.txt` list
the files' checksums.

## Updates

The app checks for a new release a minute after it starts and once a day after that.
The update downloads in the background and installs the next time you quit the app.
You can also restart it from the toast or the back panel. Releases are signed, and the
app refuses an update that isn't. If you installed from a `.deb` or `.rpm`, the app
can't update itself: it links to the new release instead.

## Upgrading from 0.12 or earlier

The legacy player (v0.12.0 and earlier) can't update itself. Download the new app
from the [latest release](https://github.com/getsubwave/subwave-desktop/releases/latest).
On Linux, the old package is called `subwave-desktop`. The new one has a different
name and won't replace it, so remove the old one yourself (`sudo apt remove
subwave-desktop`, `sudo dnf remove subwave-desktop` or `sudo pacman -R
subwave-desktop`).

## Bugs and requests

Open an [issue](https://github.com/getsubwave/subwave-desktop/issues) here. Issues
about the new app are welcome, even though its source lives elsewhere.

## Legacy code

Everything in this repository other than the releases belongs to the retired player:
Zig on the Vercel Native SDK, from v0.1 to v0.12.0. It stays here for reference and
for anyone who wants to fork it, but it is **not maintained**: no fixes, no
releases. Its old README,
with how to build it, is [LEGACY.md](LEGACY.md).

## License

The legacy code in this repository is MIT licensed, see [LICENSE](LICENSE). The
current app (0.13.0 and later) is closed source. Its downloads are free to use,
and the Studio needs a licence after its trial.
