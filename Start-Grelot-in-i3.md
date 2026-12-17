**Goal** · See a test notification now and start Grelot automatically next time. Run these commands as your normal desktop user inside i3. Leave fullscreen first.

## Check for another provider

Only one application can handle the desktop notification service in a session. If `gdbus` is missing, install `libglib2.0-bin` with APT.

```sh
gdbus call --session --dest org.freedesktop.DBus \
  --object-path /org/freedesktop/DBus \
  --method org.freedesktop.DBus.GetNameOwner org.freedesktop.Notifications
```

| Result | What to do |
| --- | --- |
| `NameHasNoOwner` | The service is free. Continue below. |
| A name such as `:1.42` | Run `grelotctl status`. If it succeeds, skip to the test. Otherwise identify the current provider with `busctl --user status org.freedesktop.Notifications`. |
| Cannot connect to the session bus | Open a terminal in the graphical session. [Check session setup](https://github.com/thamin-i/grelot/wiki/Troubleshooting). |

**Switching from Dunst?** Save a copy of the active i3 config. Look for its startup line, user service or desktop autostart entry. Disable that one entry and stop the running provider through the same mechanism. For a confirmed `dunst.service` user unit, `systemctl --user stop dunst.service` stops it for this session. Check user and system D-Bus activation entries as well. Leave package-managed files in place. Repeat the ownership check.

## Try a notification

If Grelot is not running and the service is free, run this once.

```sh
i3-msg 'exec --no-startup-id /usr/bin/grelot'
```

Give it a moment, then run both commands.

```sh
grelotctl status
grelotctl send "Grelot ready" "Right-click me to dismiss."
```

A successful status shows counts and a revision. The second command prints a number and you should see an alert near the top right. Right-click it. An ID alone only tells you a notification provider answered. [No alert?](https://github.com/thamin-i/grelot/wiki/Troubleshooting)

## Start at login

**Recommended** · Open your active i3 configuration, usually `~/.config/i3/config`. If unsure, run `i3 --moreversion` to locate the loaded file. Add this line once in the file.

```i3
exec --no-startup-id /usr/bin/grelot
```

Save the file. The line runs at your next login. The command in the previous step already covers the current session. Avoid `exec_always`, which could start a second copy after an i3 restart. Add [keyboard shortcuts](https://github.com/thamin-i/grelot/wiki/Everyday-use) if you like.

## Start on demand

**Alternative for experienced users** · Skip the i3 startup line if you choose D-Bus activation. A notification from an app will start Grelot. The `status` command needs a running daemon.

1. Check for competing `org.freedesktop.Notifications.service` entries in your user and system D-Bus service directories. Back up any user entry before replacing it.
2. Check that `DISPLAY` is set and `XAUTHORITY` points to an absolute, readable file in your X11 session. Use `dbus-update-activation-environment DISPLAY XAUTHORITY` from `dbus-bin` in that session. Repeat at login if needed.
3. Follow the [packaged activation example and guarded copy](https://github.com/thamin-i/grelot/blob/main/support/installation.md#optional-d-bus-activation). It preserves an existing service file. Use the rendered service file under `/usr/share/doc/grelot/examples/`.
4. Trigger activation with `grelotctl send "Start Grelot"`, then check `grelotctl status`.

**Next → [Everyday use](https://github.com/thamin-i/grelot/wiki/Everyday-use)** · [Configure Grelot](https://github.com/thamin-i/grelot/wiki/Configuration) · [Restore your previous provider](https://github.com/thamin-i/grelot/wiki/Updates-and-removal)
