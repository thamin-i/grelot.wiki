`grelotctl` is the companion command-line program. `send` uses the standard desktop notification service. `config validate` works offline. Other commands need a running Grelot daemon with the matching control name.

## Send, replace and dismiss one alert

```sh
(
  set -e
  id=$(grelotctl send --progress 10 "Backup" "Collecting files")
  sleep 1
  id=$(grelotctl send --replaces-id "$id" --progress 100 "Backup" "Complete")
  sleep 2
  grelotctl dismiss --id "$id"
)
```

Use the ID returned by the latest send. A fresh message accepts a summary and optionally a body. Progress takes an integer from 0 to 100. Put `--` before a summary beginning with two hyphens. The literal `--json` is reserved globally.

For a script that runs repeatedly, use a unique tag per job. With stacking enabled, repeated sends from the same application with the same tag update one live item.

```sh
grelotctl send --tag build-42 --progress 25 "Build" "Compiling"
grelotctl send --tag build-42 --progress 75 "Build" "Running tests"
```

## Pick the target

Without a selector the default is the newest eligible toast on the focused output. [Change the targeting policy](https://github.com/thamin-i/grelot/wiki/Settings-reference#keyboard) or supply `--id` for a known live ID. `--output` narrows the scope to a named output such as `DP-1`. Replace example IDs and output names before use.

| Command after `grelotctl` | What it does |
| --- | --- |
| `--version` | Show the CLI version |
| `send [--tag TAG] [--progress N] [--replaces-id ID] SUMMARY [BODY]` | Send a message and print its ID |
| `status` | Read a content-free status snapshot |
| `focus` | Open the keyboard panel |
| `next`, `previous` | Move selection |
| `actions` | Show available actions |
| `invoke` | Request the app’s default action |
| `expand` | Toggle expanded content |
| `dismiss` | Dismiss one eligible item |
| `dismiss --all` | Dismiss visible items in scope and return the count |
| `pending` | Open outstanding notifications |
| `pending purge` | Confirm deletion of saved Pending records. `--yes` bypasses the prompt. |
| `config validate` | Check the current configuration file |
| `reload` | Apply valid settings and report changes and pending restarts |
| `lock`, `unlock` | Acquire and release [private suppression holds](https://github.com/thamin-i/grelot/wiki/Monitors-and-locking) |

`focus`, `actions`, `invoke`, `expand` and single `dismiss` accept `--id` and `--output`. `next`, `previous` and `dismiss --all` accept only output scope. A control command targeting another user’s session can be denied.

## Script against JSON

```sh
grelotctl --json status
grelotctl --json send "Build complete"
grelotctl --json config validate
```

A successful send might return `{"ok":true,"result":{"id":42}}`. Status puts the revision at `result.revision` and counters under `result.snapshot`. For example, with `jq` installed, `grelotctl --json status | jq '.result.snapshot.visible_count'` prints a number.

Success output goes to stdout. Failure output goes to stderr and includes `error.category`, `error.message` and `error.dbus_error` in JSON mode. Inspect the exit code before parsing success data. Avoid capturing a lock command in diagnostics because it returns a private token.

## Exit codes

| Code | Category | Response |
| --- | --- | --- |
| 0 | Success | Use the result |
| 1 | `failed` | Read the diagnostic |
| 2 | `invalid_arguments` | Check syntax, selectors and ranges |
| 3 | `unavailable` | Check daemon, session bus and control name |
| 4 | `no_target` | Select a live item or a known output |
| 5 | `access_denied` | Check caller identity and permissions |
| 6 | `not_allowed` | Check lock state or action availability |
| 7 | `confirmation_required` | Review the operation before confirming |
| 8 | `invalid_config` | Fix the reported setting or missing file |
| 9 | `outcome_unknown` | Check state before retrying a change. The daemon may already have acted. |

**Next → [Integrate an application over D-Bus](https://github.com/thamin-i/grelot/wiki/D-Bus-integration)** · [Troubleshooting](https://github.com/thamin-i/grelot/wiki/Troubleshooting)
