Start with a terminal in your own i3 session. Run the following commands without `sudo`. Keep the output local until you have checked it for identifying details.

```sh
command -v grelot
command -v grelotctl
grelot --version
grelotctl --version
printf 'Session %s   Display %s\n' "$XDG_SESSION_TYPE" "$DISPLAY"
grelotctl status
```

## I cannot install the packages

| Symptom | First check | Fix |
| --- | --- | --- |
| Missing file or no checksum lines | `pwd` and `ls` | Open the terminal in the download folder. Use `SHA256SUMS.downloads` and the original filenames. |
| A checksum fails | Compare the system suffix and version | Stop. Get a fresh, matching pair and manifest from [the release](https://github.com/thamin-i/grelot/releases/tag/v1.0.0-rc.5). |
| Wrong architecture | `dpkg --print-architecture` | The published builds require `amd64`. |
| Unmet dependencies | `cat /etc/os-release` | Use both files from the correct row of the [package guide](https://github.com/thamin-i/grelot/wiki/Install-the-packages). Check the configured repositories and refresh indexes with `sudo apt update`. |
| Missing examples | `ls /usr/share/doc/grelot/examples` | Some installations skip docs. [Extract the examples from the daemon package](https://github.com/thamin-i/grelot/blob/main/support/installation.md#find-the-examples). |

## Nothing appears

1. **Check the provider.** If status succeeds, Grelot owns its control service. If it returns exit code 3, [check for another provider](https://github.com/thamin-i/grelot/wiki/Start-Grelot-in-i3#check-for-another-provider) and start Grelot. A notification ID can come from Dunst too.
2. **Check the session.** A blank `DISPLAY` or a bus connection failure often means the terminal is outside the desktop session. Return to i3. The daemon requires X11 and a session bus.
3. **Check visibility.** Leave fullscreen, unlock the session and check the other monitor. Look at `Locked`, `Waiting` and `Retained`, then run `grelotctl pending`.
4. **Watch startup.** If no daemon is running and both names are free, run `/usr/bin/grelot` in one terminal and the test below in a second. Read the first terminal for diagnostics. Stop that foreground copy with Ctrl+C before starting another.

```sh
grelotctl send "Test" "A local notification"
```

If Grelot exits with `name_conflict` or `names_unavailable`, look for duplicate i3 startup lines, a user service or a competing D-Bus activation file. Keep one startup method. A development CLI and packaged daemon also use different control names. Match the executables.

## It appears, but something is wrong

| Symptom | What to try |
| --- | --- |
| Keyboard panel says “No eligible target” | Send a new message and focus it immediately. With multiple outputs, try an explicit `--id` or [change the targeting policy](https://github.com/thamin-i/grelot/wiki/Command-line). |
| A notification never leaves | Critical alerts and requests with timeout zero can stay. Move the pointer away and leave the keyboard panel. |
| The message appears on another screen | Check `xrandr --listmonitors`, the output policy and sender coordinates. Send a fresh notification after changing routing. |
| No sound | Check [sound mode and the sender’s request](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound). The default mode can be silent. Check application mute, the output device and the PulseAudio-compatible server. |
| The app’s sound plays instead of my clip | Set `mode = "urgency"` and `prefer = "configured"` under `[sound]`. Check the path relative to `config.toml`. An unreadable or unsupported clip can trigger a fallback. |
| A config edit has no effect | Run `grelotctl config validate`, then `grelotctl reload`. Check the reported file, restart flag and [when the setting applies](https://github.com/thamin-i/grelot/wiki/Configuration). |
| Validation exits with 8 | A missing file, unknown key, duplicate table or invalid value fails validation. RC4 rejects `prefer` and the three `*_file` keys. [Upgrade to RC5](https://github.com/thamin-i/grelot/wiki/Updates-and-removal#upgrade) and restart the daemon. |
| A source build fails | Run `rustc --version` and `dpkg-checkbuilddeps` in the checkout. Check the [build dependencies](https://github.com/thamin-i/grelot/wiki/Build-from-source). |
| A control command exits with 9 | The daemon may already have acted. Check state before trying again. |

## Ask for help

[Search or ask in Q&A](https://github.com/thamin-i/grelot/discussions/categories/q-a) for help with installation, configuration or everyday use. Include what you want to do and what you have tried. If you prefer a guided form, [open a support issue](https://github.com/thamin-i/grelot/issues/new?template=04-support.yml).

If you can reproduce unexpected behavior, [report a bug](https://github.com/thamin-i/grelot/issues/new?template=01-bug-report.yml). Include your distribution, installation method, version and a small example with invented messages. For display issues, mention your monitors, focus and fullscreen state.

Discussions and issues are public. Remove private message text, account names, personal paths, lock tokens and sensitive screen contents. Share only the settings needed to reproduce the problem. [Report suspected vulnerabilities privately](https://github.com/thamin-i/grelot/blob/main/.github/SUPPORT.md#security).
