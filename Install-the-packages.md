**Goal** · Install Grelot without compiling anything. You’ll download three files, check them and install both packages together. Then you’ll start Grelot in i3.

## 1. Check your computer

Open a terminal **inside i3**. Copy the commands into that terminal and press Enter. Leave the shell prompt out.

```sh
cat /etc/os-release
dpkg --print-architecture
printf 'Session %s   Display %s\n' "$XDG_SESSION_TYPE" "$DISPLAY"
```

Look for Debian 13 or Ubuntu 26.04, `amd64` and an X11 display such as `:0`. Some sessions leave the session type blank. Check that you logged into i3 on X11. These packages target 64-bit Intel and AMD PCs. An ARM machine, macOS or a Wayland session needs a different environment.

## 2. Get the files

[RC5 is a pre-release](https://github.com/thamin-i/grelot/releases/tag/v1.0.0-rc.5). Pick **one row** and download all three links into the same empty folder. Keep the filenames as downloaded.

| Your system | Displays alerts | Controls Grelot | Checks the files |
| --- | --- | --- | --- |
| Debian 13 | [grelot.deb](https://github.com/thamin-i/grelot/releases/download/v1.0.0-rc.5/grelot_1.0.0-rc.5-1_debian-13-amd64.deb) | [grelotctl.deb](https://github.com/thamin-i/grelot/releases/download/v1.0.0-rc.5/grelotctl_1.0.0-rc.5-1_debian-13-amd64.deb) | [Checksums](https://github.com/thamin-i/grelot/releases/download/v1.0.0-rc.5/SHA256SUMS.downloads) |
| Ubuntu 26.04 LTS | [grelot.deb](https://github.com/thamin-i/grelot/releases/download/v1.0.0-rc.5/grelot_1.0.0-rc.5-1_ubuntu-26.04-amd64.deb) | [grelotctl.deb](https://github.com/thamin-i/grelot/releases/download/v1.0.0-rc.5/grelotctl_1.0.0-rc.5-1_ubuntu-26.04-amd64.deb) | [Checksums](https://github.com/thamin-i/grelot/releases/download/v1.0.0-rc.5/SHA256SUMS.downloads) |

The two packages are a matched pair. The longer filenames include your distribution. The checksum file is named `SHA256SUMS.downloads`. You can skip the source archives.

## 3. Verify and install

Use your file manager’s **Open in Terminal** action inside that folder. Run `ls` to check that you see the three files. Paste **only the block for your system**. The first two commands check the downloads. APT asks for your password and shows the changes it proposes. Review those changes before accepting.

### Debian 13

```sh
grep -F '  grelot_1.0.0-rc.5-1_debian-13-amd64.deb' SHA256SUMS.downloads | sha256sum -c - &&
grep -F '  grelotctl_1.0.0-rc.5-1_debian-13-amd64.deb' SHA256SUMS.downloads | sha256sum -c - &&
sudo apt install ./grelot_1.0.0-rc.5-1_debian-13-amd64.deb ./grelotctl_1.0.0-rc.5-1_debian-13-amd64.deb
```

### Ubuntu 26.04 LTS

```sh
grep -F '  grelot_1.0.0-rc.5-1_ubuntu-26.04-amd64.deb' SHA256SUMS.downloads | sha256sum -c - &&
grep -F '  grelotctl_1.0.0-rc.5-1_ubuntu-26.04-amd64.deb' SHA256SUMS.downloads | sha256sum -c - &&
sudo apt install ./grelot_1.0.0-rc.5-1_ubuntu-26.04-amd64.deb ./grelotctl_1.0.0-rc.5-1_ubuntu-26.04-amd64.deb
```

Expect **two `OK` lines** before APT starts. On a failure, stop and check the folder, filenames and distribution. Download a fresh copy from the release if a checksum differs. APT may need a network connection for dependencies.

## 4. Check the installation

```sh
command -v grelot
command -v grelotctl
grelot --version
grelotctl --version
```

Expect `/usr/bin/grelot` and `/usr/bin/grelotctl`, both reporting `1.0.0-rc.5`. APT calls that package version `1.0.0~rc.5-1`.

**Upgrading?** [Restart Grelot](https://github.com/thamin-i/grelot/wiki/Updates-and-removal#upgrade) before trying the new [per-urgency sounds](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound). Reloading settings leaves the previous daemon running.

**Nothing popped up yet?** That’s expected. Installing the packages leaves existing notification providers and your i3 configuration alone.

**Next → [Start Grelot in i3 and send your first notification](https://github.com/thamin-i/grelot/wiki/Start-Grelot-in-i3)** · [Fix an installation problem](https://github.com/thamin-i/grelot/wiki/Troubleshooting)
