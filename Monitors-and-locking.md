## Put notifications on the right screen

Run `xrandr --listmonitors` inside your X11 session. Pick one of the following values for `layout.output`.

| Value | Destination |
| --- | --- |
| `"focused"` | The monitor containing the largest share of the focused window |
| `"primary"` | The primary monitor reported by X11 |
| `"pointer"` | The monitor under the mouse pointer |
| A name such as `"DP-1"` | A matching monitor or output name |

Valid coordinates supplied by an app take priority when they land on a monitor. If the requested destination cannot be resolved, Grelot tries the primary monitor, then the pointer’s monitor, then the first available monitor. Existing toasts retain their assignment on configuration reload. Send a new message when testing.

```toml
[layout]
output = "pointer"
position = "bottom-right"
margin = 24
gap = 12

[behavior]
fullscreen = "critical-only"
max_visible = 4
```

Move the pointer, run `grelotctl send "Screen check"` and repeat on the second display. The space available after dock reservations can reduce the number of visible toasts.

## During a game or presentation

| `behavior.fullscreen` | On a fullscreen output |
| --- | --- |
| `"critical-only"` | Show critical alerts only, the default |
| `"suppress"` | Suppress all toasts on that output |
| `"show"` | Allow all urgencies |

Grelot checks visible X11 fullscreen windows and can use read-only i3 IPC for extra context. Without i3 IPC, a fullscreen split container can be missed. Other monitors can still show notifications. Screen sharing alone does not ensure fullscreen detection. Check what is visible before sharing a display.

## Lock the screen

Grelot can use systemd-logind lock state for the matching session. Its manual holds suppress notification surfaces and audio. **A screen locker such as i3lock is still required to secure the session.**

For the packaged example, install `i3lock` and `python3-gi`. Check the path before adding a binding.

```sh
ls /usr/share/doc/grelot/examples/grelot-lock.py
```

After reviewing the [locker example](https://github.com/thamin-i/grelot/blob/main/support/i3/grelot-lock.py) and confirming that you can unlock i3lock normally, choose an unused i3 shortcut.

```i3
bindsym $mod+Ctrl+l exec --no-startup-id python3 /usr/share/doc/grelot/examples/grelot-lock.py
```

Use the installed wrapper for packaged Grelot. The checkout uses a development control name. Keep the wrapper’s diagnostics available. It starts the locker even if suppression is unconfirmed. Keep an existing working locker shortcut until you have tested the new one.

## Writing your own wrapper

Each hold is independent. Acknowledge suppression before assuming it took effect. Preserve the private ID and release only your hold after a confirmed unlock. A lost reply can leave the outcome unknown. The example uses `LockWithId` and `CheckHold` against the original verified daemon. Never put tokens on the command line, in logs or in public issue reports.

If notifications remain hidden, check `grelotctl status` and the session’s actual lock state. Investigate the original wrapper and any outstanding holds. A second lock and unlock pair cannot release a different hold.

**Related** · [D-Bus contracts](https://github.com/thamin-i/grelot/wiki/D-Bus-integration) · [Pending and privacy](https://github.com/thamin-i/grelot/wiki/Pending-and-privacy)
