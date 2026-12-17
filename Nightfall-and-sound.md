[![The Nightfall palette with lilac messages, a mint progress bar and a coral critical alert](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/nightfall.webp)](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/grelot-nightfall.mp4)

[Download the film with sound](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/grelot-nightfall.mp4) · [Browse the preset](https://github.com/thamin-i/grelot/tree/main/support/themes/nightfall) · [See the exact settings](https://github.com/thamin-i/grelot/blob/main/support/themes/nightfall/config.toml)

Nightfall styles notifications. Your wallpaper, application icons and the actions each app offers stay under their own control. The film adds a separate music track. If your browser adds a prefix to a downloaded WAV filename, use the short names `droplet.wav`, `halo.wav` and `meteor.wav` referenced by the preset.

| Urgency | Accent | Download the chime |
| --- | --- | --- |
| Low | Mint | [Droplet](https://raw.githubusercontent.com/thamin-i/grelot/main/support/themes/nightfall/sounds/droplet.wav) |
| Normal | Lilac | [Halo](https://raw.githubusercontent.com/thamin-i/grelot/main/support/themes/nightfall/sounds/halo.wav) |
| Critical | Coral | [Meteor](https://raw.githubusercontent.com/thamin-i/grelot/main/support/themes/nightfall/sounds/meteor.wav) |

## Pick your version

- **Installed the RC4 packages?** Use the colors and layout. The package understands sound-theme events. Leave out the preset’s whole `[sound]` table because it uses newer keys.
- **Built current `main`?** You can use the full preset with all three local WAV files. [Build instructions](https://github.com/thamin-i/grelot/wiki/Build-from-source).

## Try it without replacing your settings

From a terminal, use `curl` to prepare a temporary copy. These commands fetch the reviewed Nightfall files from the Grelot repository. Keep this terminal open for the next step.

```sh
base=https://raw.githubusercontent.com/thamin-i/grelot/fd553abae6e6635ce9b3022c531e9d1628a12a5c804530bc19b02d87859bf49d/support/themes/nightfall
preview=$(mktemp -d) &&
mkdir -p "$preview/grelot/sounds" &&
curl -fsSL "$base/config.toml" -o "$preview/full.toml" &&
sed '/^\[sound\]/,$d' "$preview/full.toml" > "$preview/grelot/config.toml" &&
XDG_CONFIG_HOME="$preview" grelotctl config validate
```

You now have a validated **colors-only** draft. Stop if a command failed. **Only for a current source build**, run the next block to fetch the chimes and enable the complete sound table.

```sh
(
  set -e
  for sound in droplet halo meteor
  do
    curl -fsSL "$base/sounds/$sound.wav" -o "$preview/grelot/sounds/$sound.wav"
  done
  cp "$preview/full.toml" "$preview/grelot/config.toml"
  XDG_CONFIG_HOME="$preview" grelotctl config validate
)
```

Examine the result with `cat "$preview/grelot/config.toml"`. To apply it, find your [configuration directory](https://github.com/thamin-i/grelot/wiki/Configuration). For a fresh setup, this block copies a verified draft only if there is no existing Grelot directory. **Already configured?** Merge the sections you like into your file instead. Copy the three sounds into a `sounds/` folder beside it if using the full preset. Avoid overwriting existing files.

```sh
(
  set -e
  case ${XDG_CONFIG_HOME:-} in
    /*) root=$XDG_CONFIG_HOME ;;
    *)  root=$HOME/.config ;;
  esac
  test -n "$preview" && test -f "$preview/grelot/config.toml" || exit 1
  XDG_CONFIG_HOME="$preview" grelotctl config validate
  mkdir -p "$root"
  mkdir "$root/grelot"
  cp -R "$preview/grelot/." "$root/grelot/"
  grelotctl config validate && grelotctl reload
)
```

## Hear the difference

Run these one at a time with `notify-send` from `libnotify-bin`. Right-click the critical notification when finished. With the colors-only preset, a sender that requests no sound can be silent.

```sh
notify-send -u low "Darkroom" "Exporting star trails"
notify-send -u normal "Mira" "Meet me on the roof in five?"
notify-send -u critical "Skywatch" "Meteor shower peaking"
```

For sound-theme events on RC4, merge this into your file. Playback depends on your installed desktop sound theme.

```toml
[sound]
mode = "urgency"
normal = "message-new-instant"
critical = "dialog-warning"
volume = 0.6
on_replace = "never"
```

## How Grelot chooses audio

- `sender` uses the application’s requested file or sound name. `off` silences alerts.
- `urgency` adds the configured urgency choices. The default order on current source is sender file, sender theme event, configured file, urgency theme event. With `prefer = "configured"` the configured file comes first. Unusable candidates can fall through to the next choice.
- Use PCM WAV or Ogg Vorbis clips of up to five seconds. Use an absolute path or a path relative to `config.toml`, up to 1,024 UTF-8 bytes. Avoid `~`, environment variables, parent-directory components and URLs. Empty paths skip the file.
- A sender’s silence request, a lock hold, `mode = "off"` or zero volume can suppress playback. Check the PulseAudio-compatible server and output device before changing the theme.

## Keep progress updates quiet

`on_replace = "never"` silences replacements. `always` permits each eligible replacement. `changed` permits a new sound source or escalation to critical. `cooldown` spaces playback using `cooldown_ms`, with an exception for escalation to critical. These policies still honor suppression and mute.

**Next → [Settings reference](https://github.com/thamin-i/grelot/wiki/Settings-reference#sound)** · [Fix silent notifications](https://github.com/thamin-i/grelot/wiki/Troubleshooting)
