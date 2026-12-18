[![The Nightfall palette with lilac messages, a mint progress bar and a coral critical alert](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/nightfall.webp)](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/grelot-nightfall.mp4)

[Download the film with sound](https://raw.githubusercontent.com/thamin-i/grelot/main/assets/grelot-nightfall.mp4) · [Browse the preset](https://github.com/thamin-i/grelot/tree/v1.0.0-rc.6/support/themes/nightfall) · [See the exact settings](https://github.com/thamin-i/grelot/blob/v1.0.0-rc.6/support/themes/nightfall/config.toml)

Nightfall styles notifications. Your wallpaper, application icons and the actions each app offers stay under their own control. The film adds a separate music track. If your browser adds a prefix to a downloaded WAV filename, use the short names `droplet.wav`, `halo.wav` and `meteor.wav` referenced by the preset.

| Urgency | Accent | Download the chime |
| --- | --- | --- |
| Low | Mint | [Droplet](https://raw.githubusercontent.com/thamin-i/grelot/v1.0.0-rc.6/support/themes/nightfall/sounds/droplet.wav) |
| Normal | Lilac | [Halo](https://raw.githubusercontent.com/thamin-i/grelot/v1.0.0-rc.6/support/themes/nightfall/sounds/halo.wav) |
| Critical | Coral | [Meteor](https://raw.githubusercontent.com/thamin-i/grelot/v1.0.0-rc.6/support/themes/nightfall/sounds/meteor.wav) |

## Try it without replacing your settings

[RC6 packages](https://github.com/thamin-i/grelot/wiki/Install-the-packages) and builds from the RC6 tag support the full preset. The same preset works on RC5. Restart Grelot after upgrading. On RC4, use the colors-only option below or [upgrade both packages](https://github.com/thamin-i/grelot/wiki/Updates-and-removal#upgrade).

In a terminal with `curl` installed, create a temporary copy. Keep the terminal open for the next steps. Stop if a command fails.

```sh
base=https://raw.githubusercontent.com/thamin-i/grelot/v1.0.0-rc.6/support/themes/nightfall
preview=$(mktemp -d) &&
mkdir -p "$preview/grelot" &&
curl -fsSL "$base/config.toml" -o "$preview/full.toml"
```

**Colors and chimes on RC6** · Download all three clips, keeping the names and folder used in the preset.

```sh
(
  set -e
  test -n "$preview" && test -s "$preview/full.toml" || exit 1
  mkdir -p "$preview/grelot/sounds"
  for sound in droplet halo meteor
  do
    curl -fsSL "$base/sounds/$sound.wav" -o "$preview/grelot/sounds/$sound.wav"
  done
  cp "$preview/full.toml" "$preview/grelot/config.toml"
  XDG_CONFIG_HOME="$preview" grelotctl config validate
)
```

**Colors only on RC4, RC5 or RC6** · To keep the default sound behavior, run this block in place of the chime download. It strips the final `[sound]` table from the pinned preset.

```sh
test -n "$preview" && test -s "$preview/full.toml" &&
sed '/^\[sound\]/,$d' "$preview/full.toml" > "$preview/grelot/config.toml" &&
XDG_CONFIG_HOME="$preview" grelotctl config validate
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

## Use your own clips

To change only the audio, put your files in a `sounds/` folder beside `config.toml`. Merge these keys into your existing `[sound]` table or create it once. Substitute your own filenames.

```toml
[sound]
mode = "urgency"
prefer = "configured"
low_file = "sounds/droplet.wav"
normal_file = "sounds/halo.wav"
critical_file = "sounds/meteor.wav"
on_replace = "never"
```

Run `grelotctl config validate && grelotctl reload` and repeat the three notifications above. Validation checks the settings. Playback also requires readable, decodable files.

For desktop sound-theme events instead, use the following table on RC4, RC5 or RC6. Playback depends on your installed sound theme.

```toml
[sound]
mode = "urgency"
normal = "message-new-instant"
critical = "dialog-warning"
volume = 0.6
on_replace = "never"
```

## How Grelot chooses audio

- `sender` is the default mode. It uses the application’s requested file or sound name. `off` silences alerts.
- `urgency` adds the configured urgency choices. The default order in RC6 is sender file, sender theme event, configured file, urgency theme event. With `prefer = "configured"` the configured file comes first. Unusable candidates can fall through to the next choice.
- Use PCM WAV or Ogg Vorbis clips up to five seconds and 8 MiB each, in mono or stereo at 8–48 kHz. Use an absolute path or a path relative to `config.toml`, up to 1,024 UTF-8 bytes. Avoid `~`, environment variables, parent-directory components and URLs. Empty paths skip the file.
- A sender’s silence request, a lock hold, `mode = "off"` or zero volume can suppress playback. Check the PulseAudio-compatible server and output device before changing the theme.

## Keep progress updates quiet

`on_replace = "never"` silences replacements. `always` permits each eligible replacement. `changed` permits a new sound source or escalation to critical. `cooldown` spaces playback using `cooldown_ms`, with an exception for escalation to critical. These policies still honor suppression and mute.

**Next → [Settings reference](https://github.com/thamin-i/grelot/wiki/Settings-reference#sound)** · [Fix silent notifications](https://github.com/thamin-i/grelot/wiki/Troubleshooting)
