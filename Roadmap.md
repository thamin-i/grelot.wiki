Grelot is a notification daemon for **i3 on X11**. This page separates what you can install today from work being considered for a later release. The [milestones](https://github.com/thamin-i/grelot/milestones) track accepted work. No release date has been set.

## Available today

[1.0.0-rc.6](https://github.com/thamin-i/grelot/releases/tag/v1.0.0-rc.6) is a **pre-release**. Choose the matching `grelot` and `grelotctl` packages for [Debian 13](https://github.com/thamin-i/grelot/wiki/Install-the-packages#debian-13) or [Ubuntu 26.04 LTS](https://github.com/thamin-i/grelot/wiki/Install-the-packages#ubuntu-2604-lts) on amd64, then [start Grelot in i3](https://github.com/thamin-i/grelot/wiki/Start-Grelot-in-i3).

- Use [keyboard actions](https://github.com/thamin-i/grelot/wiki/Everyday-use) and revisit outstanding notifications in [Pending](https://github.com/thamin-i/grelot/wiki/Pending-and-privacy).
- Give low, normal and critical alerts different [sounds and colors](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound).
- Send and update notifications from the [command line](https://github.com/thamin-i/grelot/wiki/Command-line) or [D-Bus](https://github.com/thamin-i/grelot/wiki/D-Bus-integration).

RC6 updates the X11 client libraries to x11rb 0.14.0 and the SVG renderer to resvg 0.50.0. RC5 configurations remain compatible.

## Now · Qualify 1.0.0

The [1.0.0 milestone](https://github.com/thamin-i/grelot/milestone/1) tracks confirmed release blockers and necessary fixes within the agreed V1 scope. The focus is reliability on both supported distributions.

Before publishing, the maintainer checks the exact packages for installation, upgrades, rollback and recovery. The [release checklist](https://github.com/thamin-i/grelot/blob/main/support/releases.md) also requires desktop, accessibility and resilience review. Passing CI or clearing the milestone alone does not approve a release.

**Want to help?** Try the [installation guide](https://github.com/thamin-i/grelot/wiki/Install-the-packages) in a test session. If a step fails, [report a reproducible bug](https://github.com/thamin-i/grelot/issues/new?template=01-bug-report.yml) or [suggest a clearer instruction](https://github.com/thamin-i/grelot/issues/new?template=03-documentation.yml).

## Next · Accepted improvements for 1.1.0

The [1.1.0 milestone](https://github.com/thamin-i/grelot/milestone/2) is reserved for improvements accepted after V1. Each assigned issue should describe the problem, agreed behavior and how to check the result. An empty milestone means no work has been assigned yet.

## Exploring · Notification center

A future notification center could give you a dedicated place to browse notifications. How would you use it differently from Pending? [Share your workflow in Ideas](https://github.com/thamin-i/grelot/discussions/categories/ideas). This idea has no assigned version or delivery date.

## How a proposal moves forward

Discuss an idea first if the behavior is still open. Once the change is concrete, [open a feature request](https://github.com/thamin-i/grelot/issues/new?template=02-feature-request.yml) and link the discussion. The maintainer assigns accepted work to a milestone. Follow the linked issue for progress and [Releases](https://github.com/thamin-i/grelot/releases) for published builds.

For setup help, [ask in Q&A](https://github.com/thamin-i/grelot/discussions/categories/q-a). Keep private notifications and credentials out of public posts. [Report suspected vulnerabilities privately](https://github.com/thamin-i/grelot/blob/main/SECURITY.md).
