Grelot works with no configuration file. Make one small change first, check the result, then customize the rest. The file uses TOML, with settings grouped under headings such as `[behavior]`.

## Find or create the file

The usual path is `~/.config/grelot/config.toml`. An absolute `XDG_CONFIG_HOME` changes the base directory. Run this in the same terminal you use for Grelot.

```sh
case ${XDG_CONFIG_HOME:-} in
  /*) root=$XDG_CONFIG_HOME ;;
  *)  root=$HOME/.config ;;
esac
file="$root/grelot/config.toml"
mkdir -p "$root/grelot"
if [ ! -e "$file" ] && [ ! -L "$file" ]; then
  (set -C && printf '[behavior]\ndefault_timeout_ms = 8000\n' > "$file")
fi
printf 'Edit %s\n' "$file"
grelotctl config validate
```

This creates a small file only if none exists. For a full example use the `defaults.toml` shipped in `/usr/share/doc/grelot/examples/`, or read the [RC5 sample](https://github.com/thamin-i/grelot/blob/v1.0.0-rc.5/tests/fixtures/defaults.toml) for the packaged version. For a development checkout, compare the [main sample](https://github.com/thamin-i/grelot/blob/main/tests/fixtures/defaults.toml).

## Make your first edit

Open the printed file in a text editor. If you already have a `[behavior]` section, update the keys there. TOML rejects repeated headings and duplicate keys. Settings you omit use built-in defaults.

```toml
[behavior]
default_timeout_ms = 8000
max_visible = 3
pause_on_hover = "always"
```

Save the file and test.

```sh
grelotctl config validate && grelotctl reload
grelotctl send "Eight seconds" "Move the pointer away to let the timer run."
```

The validator is silent on success. A reload can show an empty list if auto-reload ran first. For this test use a new normal notification. A sender can specify its own timeout.

## Try a different layout

This example puts the newest alert closest to the bottom-left corner. The alerts share a width that adapts to their content. Merge each section once.

```toml
[layout]
position = "bottom-left"
stack_order = "newest-first"
width_mode = "stack"
min_width = 300
max_width = 500
gap = 12

[theme]
font = "sans-serif 11"
background = "#10162b"
text = "#f4f6ff"
corner_radius = 14

[theme.urgency.critical]
accent = "#ff768a"
border = "#ff768a"
show_urgency_label = true
```

## When does a change take effect?

| Change | When you see it |
| --- | --- |
| Appearance, placement within a monitor, limits, controls | After a successful reload |
| Destination monitor, timeout, stacking tags and most sound choices | On a new notification or replacement |
| `sound.mode` | Muting applies immediately. Source selection uses the next send or replacement. |
| `pending.recovery` | At the next startup |
| `behavior.icon_mode` | After a restart. `grelotctl status --json` reports a pending restart. |

Grelot watches the file by default and waits 250 ms after the last edit. With `config.auto_reload = false`, use `grelotctl reload` manually. A failed reload keeps the last working settings. If you want to go back to defaults, back up your file, replace the contents with a TOML comment such as `# Use defaults` and reload. Simply deleting the file can leave the old live settings in place.

## Check a draft before applying it

This tests a separate file named `draft.toml` in the current directory. The running daemon keeps its own configuration.

```sh
(
  set -e
  preview=$(mktemp -d)
  mkdir "$preview/grelot"
  cp draft.toml "$preview/grelot/config.toml"
  XDG_CONFIG_HOME="$preview" grelotctl --json config validate
)
```

Validation checks syntax, keys and values. It cannot tell you whether a monitor is plugged in, a font is installed or an audio file plays.

**Next → [Settings reference](https://github.com/thamin-i/grelot/wiki/Settings-reference)** · [Nightfall and sound](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound) · [Monitors and locking](https://github.com/thamin-i/grelot/wiki/Monitors-and-locking)
