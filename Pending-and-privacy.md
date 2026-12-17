**Pending** lets you act on outstanding messages after a toast leaves the screen. It is not a permanent archive of everything that has been displayed.

## Read the status

```sh
grelotctl status
grelotctl pending
```

| Status field | Meaning |
| --- | --- |
| Visible | Toasts currently shown |
| Waiting | Notifications waiting for a slot or for suppression to end |
| Retained | Live notifications available after the display timer ran out |
| Pending | Outstanding items available to the list, including recovered entries |
| Locked | Notification suppression is active |
| Pending open | The list window is open |

The counts can overlap. Transient messages stay out of Pending. A default-timeout, nontransient message normally moves to Retained after five seconds of display. An ordinary message with a positive app-specified timeout closes when it expires. A timeout of zero requests no automatic expiry. Critical messages stay by default.

## Choose the right dismissal

| Goal | Action |
| --- | --- |
| Close one item | Right-click the toast or dismiss the row in Pending |
| Close visible toasts | `grelotctl dismiss --all` |
| Close everything listed, including waiting items | Use **Dismiss all** in Pending after reviewing the list |
| Erase saved Pending data | Use the separate purge command below |

## Keep outstanding messages across restarts

Memory-only is the default. To opt in, merge this table into [your configuration](https://github.com/thamin-i/grelot/wiki/Configuration).

```toml
[pending]
persistent = true
recovery = "summary"
max_age_hours = 168
max_saved_items = 1000
```

A week and 1,000 entries are the default bounds. Zero disables the corresponding bound. The recovery choice takes effect on startup.

| Mode | On the next start |
| --- | --- |
| `summary` | Announce a summary of recovered items |
| `silent` | Restore them directly into Pending |
| `replay-critical` | Also show recovered critical items as silent toasts |

Recovered messages can be dismissed. Their old application actions are unavailable. A live notification ID is scoped to the current daemon. Use the list to inspect recovered items.

## Protect or remove saved text

The database lives at `$XDG_STATE_HOME/grelot/pending.sqlite3` or normally `~/.local/state/grelot/pending.sqlite3`. It can contain private text. Grelot uses filesystem permissions and has no application-level database encryption. Keep the database and related files out of bug reports.

**To erase saved entries intentionally**, run `grelotctl pending purge` in a terminal and review the prompt. This preserves live notifications. The noninteractive form `grelotctl pending purge --yes` skips the prompt. A purge cannot reach independent backups. Package removal also leaves user data in place.

For a shared computer, leave persistence disabled and review [lock and fullscreen behavior](https://github.com/thamin-i/grelot/wiki/Monitors-and-locking).
