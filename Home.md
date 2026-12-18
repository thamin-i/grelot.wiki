![Grelot](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/banner.svg)

Grelot puts notifications on your **i3 desktop running X11**. Reply to a message, follow an export or bring back a waiting alert without reaching for the mouse.

## What would you like to do?

| Goal | Start here | Then |
| --- | --- | --- |
| Get a notification on screen | [Install the two packages](https://github.com/thamin-i/grelot/wiki/Install-the-packages) | [Start Grelot in i3](https://github.com/thamin-i/grelot/wiki/Start-Grelot-in-i3) |
| Make it fit my desktop | [Configure Grelot](https://github.com/thamin-i/grelot/wiki/Configuration) | [Try Nightfall and its sounds](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound) |
| Use it in a script | [Send a notification](https://github.com/thamin-i/grelot/wiki/Command-line) | [Connect an app over D-Bus](https://github.com/thamin-i/grelot/wiki/D-Bus-integration) |
| Work on the code | [Build from source](https://github.com/thamin-i/grelot/wiki/Build-from-source) | [Make a first contribution](https://github.com/thamin-i/grelot/wiki/Contributing) |
| Fix something | [Diagnose a problem](https://github.com/thamin-i/grelot/wiki/Troubleshooting) | [Switch versions or restore my setup](https://github.com/thamin-i/grelot/wiki/Updates-and-removal) |

**Debian 13 or Ubuntu 26.04 LTS on amd64?** [Start with the prebuilt packages](https://github.com/thamin-i/grelot/wiki/Install-the-packages). You can leave Rust, Git and Docker out of this installation.

[![Nightfall showing a message with quick replies, an export at 72% and a critical sky alert](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/nightfall.webp)](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/grelot-nightfall.mp4)

[Download the 32.5-second film with sound](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/grelot-nightfall.mp4) · [Use this theme](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound)

## Find your way around

- **At your desk** · [Mouse and keyboard](https://github.com/thamin-i/grelot/wiki/Everyday-use) · [Pending and privacy](https://github.com/thamin-i/grelot/wiki/Pending-and-privacy) · [Monitors, fullscreen and locking](https://github.com/thamin-i/grelot/wiki/Monitors-and-locking)
- **Fine tuning** · [All settings and defaults](https://github.com/thamin-i/grelot/wiki/Settings-reference) · [Command line and JSON](https://github.com/thamin-i/grelot/wiki/Command-line) · [Optional D-Bus startup](https://github.com/thamin-i/grelot/wiki/Start-Grelot-in-i3#start-on-demand)
- **Development** · [Architecture](https://github.com/thamin-i/grelot/wiki/Architecture) · [Tests and packaging](https://github.com/thamin-i/grelot/wiki/Testing-and-packaging) · [Open issues](https://github.com/thamin-i/grelot/issues)
- **Community** · [Ask a question](https://github.com/thamin-i/grelot/discussions/categories/q-a) · [Share your setup](https://github.com/thamin-i/grelot/discussions/categories/show-and-tell) · [Roadmap](https://github.com/thamin-i/grelot/wiki/Roadmap)

## Which instructions match my version?

The guides use [1.0.0-rc.6](https://github.com/thamin-i/grelot/releases/tag/v1.0.0-rc.6), a **pre-release**. RC6 updates the X11 and SVG libraries. Your RC5 settings still work. [Try the three Nightfall chimes](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound) or keep the default behavior and let applications choose their sounds.

**Already on RC4?** [Upgrade both packages and restart Grelot](https://github.com/thamin-i/grelot/wiki/Updates-and-removal#upgrade) before enabling per-urgency sound files.
