Hostdeck runs on 64-bit PCs and ARM computers with **Debian 13**, **Ubuntu 26.04**, **Fedora 44** or anything newer, and on up-to-date Arch-based systems.

## Install

### Debian and Ubuntu

1. Download the `.deb` file from the [latest release](https://github.com/revtex/hostdeck/releases/latest). Most computers need the one ending in `amd64`; ARM computers need `arm64`.
2. Open a terminal in your downloads folder and run:

```sh
sudo apt install ./hostdeck_*.deb
```

### Fedora

1. Download the `.rpm` file from the [latest release](https://github.com/revtex/hostdeck/releases/latest): `x86_64` for most computers, `aarch64` for ARM.
2. Open a terminal in your downloads folder and run:

```sh
sudo dnf install ./hostdeck-*.rpm
```

### Arch, CachyOS and Manjaro

You need `git` and the `base-devel` package. These commands fetch the released program and install it with pacman:

```sh
git clone https://github.com/revtex/hostdeck.git
cd hostdeck/packaging/aur/hostdeck-bin
makepkg -si
```

### Other distributions

Install GTK 4 (4.18 or newer), libadwaita (1.7 or newer) and VTE for GTK 4 (0.70 or newer) from your distribution. Then download the `.tar.gz` file for your computer from the [latest release](https://github.com/revtex/hostdeck/releases/latest) and unpack it into your home folder:

```sh
tar -xzf hostdeck-*-linux.tar.gz --strip-components=1 -C ~/.local
```

If Hostdeck doesn't show up in your menu, `~/.local/bin` is missing from your `PATH`. Add it, then log out and back in.

## Start it

Look for **Hostdeck** in your applications menu, or run `hostdeck` in a terminal.

## Update

Hostdeck doesn't update itself. When there's a [new release](https://github.com/revtex/hostdeck/releases), download it and run the same install command again. On Arch, run `git pull` in the `hostdeck` folder first, then `makepkg -si` again.

Close Hostdeck and open it again afterwards. Your connections and settings are kept.

## Uninstall

| You installed with | Run |
| --- | --- |
| the `.deb` | `sudo apt remove hostdeck` |
| the `.rpm` | `sudo dnf remove hostdeck` |
| pacman | `sudo pacman -R hostdeck-bin` |

If you unpacked the `.tar.gz`, remove its files:

```sh
rm ~/.local/bin/hostdeck
rm ~/.local/share/applications/io.github.revtex.Hostdeck.desktop
rm ~/.local/share/icons/hicolor/scalable/apps/io.github.revtex.Hostdeck.svg
rm ~/.local/share/licenses/hostdeck/LICENSE
```

Uninstalling leaves your connections in `~/.config/hostdeck`, so they're still there if you come back. Delete that folder too if you're finished with it.

## Optional extras

Everything works out of the box except these, which use another program. Hostdeck tells you if you need one that's missing.

| Install | To use |
| --- | --- |
| `mosh` | [Mosh](Other-Connection-Types#mosh) connections |
| `docker` | terminals in [Docker](Other-Connection-Types#docker) containers |
| `kubectl` | terminals in [Kubernetes](Other-Connection-Types#kubernetes) pods |
| FreeRDP 3 | [RDP in its own window](Remote-Desktops#if-a-windows-pc-doesnt-work-well-in-the-tab) |

**Next:** [connect to your first server](Getting-Started)
