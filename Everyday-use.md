A **toast** is the small notification that appears on your desktop. **Pending** is the list of outstanding notifications. You can try the steps below with the defaults.

## Take a quick tour

```sh
grelotctl send "A first message" "Leave this one alone for five seconds."
```

Wait until it leaves the screen, then run `grelotctl pending`. An ordinary message sent with the default timeout stays available there until dismissed. Close Pending and try a second alert.

```sh
grelotctl send "A second message" "Try the keyboard panel." && grelotctl focus
```

If the panel cannot find a target, try the [targeting examples](https://github.com/thamin-i/grelot/wiki/Command-line). Focus normally follows the active output.

## Use the mouse

- **Hover** to pause the countdown with the default settings.
- **Right-click** to dismiss the toast, or use its close button.
- **Click the body** to invoke the app’s default action when present. Otherwise the default fallback is expansion. Try a long message.
- **Choose a button** to send the associated action back to the app. A reply such as “On my way” has to be provided by that app. Extra actions can appear under **More**.
- **Open a link** by selecting it and reviewing the destination if asked. A visible label can differ from its destination.

## Use the keyboard

Run `grelotctl focus` or bind it in i3. Once the compact keyboard panel has focus, use these keys.

| Key | Action |
| --- | --- |
| `j` or ↓ | Next notification |
| `k` or ↑ | Previous notification |
| Tab or Shift+Tab | Next or previous control |
| Enter | Activate the selected control |
| Space | Toggle expansion |
| Delete | Dismiss the selected item |
| Escape | Leave the panel |

## Make shortcuts available everywhere in i3

Choose unused combinations and copy the lines you want into your active i3 config. `$mod` is the modifier defined in that file. Check existing bindings before saving.

```i3
bindsym $mod+Shift+n exec --no-startup-id grelotctl focus
bindsym $mod+Ctrl+n exec --no-startup-id grelotctl pending
bindsym $mod+Ctrl+d exec --no-startup-id grelotctl dismiss
```

Run `i3-msg reload`, send another message and try the first shortcut. Global shortcuts belong to i3. The [keyboard settings](https://github.com/thamin-i/grelot/wiki/Settings-reference#keyboard) control keys inside the panel.

## Watch a job finish

```sh
for percent in 10 35 65 90 100
do
  grelotctl send --tag demo-export --progress "$percent" "Export" "Rendering frames"
  sleep 1
done
```

You should see one progress bar update. The repeated tag tells Grelot which message to replace.

**Next → [Customize the defaults](https://github.com/thamin-i/grelot/wiki/Configuration)** · [Understand Pending](https://github.com/thamin-i/grelot/wiki/Pending-and-privacy) · [Script a notification](https://github.com/thamin-i/grelot/wiki/Command-line)
