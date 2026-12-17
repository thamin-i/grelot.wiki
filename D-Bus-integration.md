If your app only needs to post an alert, use the standard **Desktop Notifications** service on the user’s session bus. Grelot also exposes a separate **Control1** interface for desktop tools. [Shell examples](https://github.com/thamin-i/grelot/wiki/Command-line) cover most common tasks.

## Inspect the running service

```sh
gdbus call --session --dest org.freedesktop.Notifications \
  --object-path /org/freedesktop/Notifications \
  --method org.freedesktop.Notifications.GetServerInformation
gdbus call --session --dest org.freedesktop.Notifications \
  --object-path /org/freedesktop/Notifications \
  --method org.freedesktop.Notifications.GetCapabilities
```

Check the server name and capabilities at runtime. Grelot reports protocol version 1.3. Its capabilities include actions, action icons, body markup, hyperlinks, images, persistence and sound. It advertises one of `icon-multi` and `icon-static`. Disk persistence is an independent user preference.

## Send an alert

```sh
gdbus call --session --dest org.freedesktop.Notifications \
  --object-path /org/freedesktop/Notifications \
  --method org.freedesktop.Notifications.Notify \
  'Example' 0 '' 'Export' 'Rendering the last scene' '[]' \
  "{'urgency': <byte 1>, 'value': <int32 72>}" 5000
```

Expect a tuple containing an unsigned ID. The sample uses a five-second explicit timeout. For interactive notifications keep the sender connected to receive signals.

| `Notify` argument, in order | D-Bus type | Example or meaning |
| --- | --- | --- |
| App name | `s` | `Example` |
| Replacement ID | `u` | Zero to create, otherwise a known live ID |
| App icon | `s` | Empty string if omitted |
| Summary, body | `s`, `s` | Short title and optional detail |
| Actions | `as` | Alternating action keys and labels, such as `["open","Open"]` |
| Hints | `a{sv}` | Typed values, including urgency byte 0, 1 or 2 |
| Expiry | `i` | Milliseconds, `-1` for server default, `0` for no automatic expiry |

`CloseNotification(u)` closes an item. Handle `NotificationClosed(uu)`, `ActionInvoked(us)` and, when provided, `ActivationToken(us)`. Treat the action key as an application-defined identifier. Bind subscriptions to the server owner and forget stale IDs when it changes.

## Replacements and progress

- Prefer an explicit `replaces_id` for a known live item. A stale ID can fail. The daemon checks ownership and does not fall back to a tag on a failed explicit replacement.
- For an eligible tagged update, Grelot matches the exact nonempty app name and tag. It skips resident and critical predecessors, and items still owned by another connection. The newest eligible match wins.
- With `compatibility.stack_tags` enabled, the first nonempty string wins in this order — `synchronous`, `private-synchronous`, `x-canonical-private-synchronous`, `x-dunst-stack-tag`. `grelotctl send --tag` uses the last of these.
- Set `value` as a signed 32-bit integer between 0 and 100. Replace the same job as it progresses. Use `suppress-sound` when the app needs silence.

## Control a running Grelot instance

| Build | Bus name and interface | Object path |
| --- | --- | --- |
| Package | `io.github.thamin_i.Grelot.Control1` | `/io/github/thamin_i/Grelot/Control1` |
| Development | `io.github.grelot_development.Grelot.Control1` | `/io/github/grelot_development/Grelot/Control1` |

1. Resolve both the standard name and the control name through `org.freedesktop.DBus.GetNameOwner`. Require the same unique connection.
2. Send controls to that unique owner with auto-start disabled. Watch ownership changes and recheck before further operations.
3. Subscribe to `StatusChanged(t)` and read `GetStatus` for a fresh revision and snapshot. The signal is a reason to refresh. Never infer notification content from a counter.

| Methods | In | Out |
| --- | --- | --- |
| `Focus`, `Dismiss`, `InvokeDefault`, `ShowActions`, `ToggleExpand` | `a{sv}` | Empty |
| `Next`, `Previous` | `a{sv}` | Empty |
| `DismissAll` | `a{sv}` | `u` |
| `OpenPending` | Empty | Empty |
| `PurgePending` | `b` | `t` |
| `Lock` | Empty | `s` |
| `LockWithId`, `CheckHold` | `s` | `s` |
| `Unlock` | `s` | Empty |
| `GetStatus` | Empty | `ta{sv}` |
| `Reload` | Empty | `asa{s(vv)}` |

Target dictionaries accept `id` as a nonzero `u` and `output` as a nonempty `s`. Navigation and bulk dismissal accept only output scope. Duplicate entries, unknown keys and wrong types are errors. An empty dictionary uses the applicable defaults. `PurgePending` requires explicit confirmation.

Keep hold identifiers private. For CLI integration, `grelotctl unlock` reads the identifier through a nonterminal pipe until EOF. If a reply is lost, check what happened before repeating a mutation. See the [foreground wrapper](https://github.com/thamin-i/grelot/blob/main/support/i3/grelot-lock.py) and [lock behavior](https://github.com/thamin-i/grelot/wiki/Monitors-and-locking).

**Contracts** · [Method and signal signatures](https://github.com/thamin-i/grelot/blob/main/tests/fixtures/interfaces.txt) · [Control1](https://github.com/thamin-i/grelot/blob/main/support/Control1.md) · [Wire types](https://github.com/thamin-i/grelot/tree/main/crates/grelot-protocol/src)
