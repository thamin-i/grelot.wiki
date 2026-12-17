[Find your config file](https://github.com/thamin-i/grelot/wiki/Configuration) · [RC5 defaults](https://github.com/thamin-i/grelot/blob/v1.0.0-rc.5/tests/fixtures/defaults.toml) · [Current defaults](https://github.com/thamin-i/grelot/blob/main/tests/fixtures/defaults.toml) · [Schema](https://github.com/thamin-i/grelot/blob/main/crates/grelot-config/src/model.rs)

Use one TOML table per heading. Strings need quotes. Counts and durations are integers. Dimensions are pixels unless noted. `_ms` means milliseconds. Listed defaults apply when a setting is omitted. See [reload timing](https://github.com/thamin-i/grelot/wiki/Configuration#when-does-a-change-take-effect) before testing.

## Config

| `[config]` | Default | Meaning |
| --- | --- | --- |
| `auto_reload` | `true` | Watch for edits |
| `reload_debounce_ms` | `250` | Delay after an edit, zero or more |

## Layout

| `[layout]` | Default | Choices and constraints |
| --- | --- | --- |
| `output` | `"focused"` | `focused`, `primary`, `pointer` or a monitor name. [Routing details](https://github.com/thamin-i/grelot/wiki/Monitors-and-locking) |
| `position` | `"top-right"` | `top-left`, `top-right`, `bottom-left`, `bottom-right` |
| `stack_order` | `"oldest-first"` | `oldest-first`, `newest-first`, `urgency-first` |
| `margin`, `gap` | `16`, `10` | Outside inset and space between toasts, each 0–256 |
| `padding`, `icon_size` | `12`, `32` | Padding ≥ 0, icon size ≥ 1 |
| `width_mode` | `"fixed"` | `fixed` for one width, `content` for independent sizing, `stack` for a shared content width |
| `width` | `420` | Fixed width, 200–4096 |
| `min_width`, `max_width` | `240`, `420` | Content bounds, each 200–4096, minimum ≤ maximum |
| `max_height` | `320` | Collapsed height limit, 96–4096 |
| `max_body_lines` | `4` | At least one line |
| `expanded_max_height` | `600` | Positive height for expanded content |
| `max_visible_actions` | `3` | At least one visible button slot |

## Theme

Each property is available under `[theme]` and under `[theme.urgency.low]`, `[theme.urgency.normal]` and `[theme.urgency.critical]`. An explicit urgency value wins, followed by an explicit global value, then that urgency’s built-in value. For example, setting a global border also changes critical toasts unless you set their border separately.

| Key | Built-in value | Format |
| --- | --- | --- |
| `background` | `"#20242b"` | Quoted `#RRGGBB` |
| `text` | `"#e6e8eb"` | Quoted `#RRGGBB` |
| `border` | `"#3a414b"`, critical `"#f87171"` | Quoted `#RRGGBB` |
| `accent` | Low `"#94a3b8"`, normal `"#89b4fa"`, critical `"#f87171"` | Quoted `#RRGGBB` |
| `font` | `"sans-serif 10"` | Family and point size, 6–72. Check long labels at larger sizes. |
| `corner_radius` | `10` | 0–64 |
| `border_width` | `1` | 0–16 |
| `accent_width` | Low `2`, normal `4`, critical `6` | Positive integer |
| `show_urgency_label` | `true` for critical, `false` otherwise | Boolean |

## Behavior and compatibility

| `[behavior]` | Default | Choices and constraints |
| --- | --- | --- |
| `default_timeout_ms` | `5000` | 1–2147483647 for senders using the default timeout |
| `critical_respect_timeout` | `false` | Allow an explicit positive timeout for critical alerts when true |
| `fullscreen` | `"critical-only"` | `show`, `critical-only`, `suppress` |
| `pause_on_hover` | `"always"` | `always`, `default-only` for a sender-requested default timer, `never` |
| `body_click_fallback` | `"expand"` | `expand`, `dismiss`, `none` when there is no default action |
| `max_visible` | `5` | 1–20 per output, subject to available space |
| `icon_mode` | `"multi"` | `multi` or `static`. Restart to change the advertised capability. |

Under `[compatibility]`, `stack_tags = true` enables [tag-based replacement](https://github.com/thamin-i/grelot/wiki/D-Bus-integration). A new send or replacement uses the updated setting.

## Progress

| `[progress]` | Default | Meaning |
| --- | --- | --- |
| `enabled`, `show_percentage` | Both `true` | Draw the bar and its numeric label |
| `height`, `corner_radius` | `6`, `3` | Height ≥ 1, radius ≥ 0 |
| `foreground`, `background` | Omitted | Optional quoted `#RRGGBB` colors. The bar uses theme-derived colors by default. |
| `animate`, `animation_duration_ms` | `true`, `100` | Interpolate updates over a nonnegative duration |

## Animation

| `[animation]` | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Enable toast transitions |
| `appear`, `dismiss` | `"fade-slide"`, `"fade"` | Each accepts `none`, `fade`, `slide`, `fade-slide` |
| `appear_duration_ms`, `dismiss_duration_ms` | `150`, `100` | Nonnegative durations |
| `reposition_duration_ms`, `expand_duration_ms` | `150`, `150` | Nonnegative durations |
| `slide_distance` | `12` | Zero or more pixels |
| `easing` | `"ease-out"` | `ease-out` or `linear` |

For reduced motion set `animation.enabled = false` and `progress.animate = false`.

## Links

| `[links]` | Default | Choices |
| --- | --- | --- |
| `auto_detect` | `true` | Detect URLs in text |
| `confirmation` | `"conditional"` | `always`, `conditional`, `never`. Conditional prompts when the complete destination is not shown verbatim. |
| `on_open` | `"smart"` | `keep`, `dismiss`, `smart`. Smart closes a nonresident message with one link and no actions. Resident messages remain. |
| `allowed_schemes` | `["https", "http"]` | Only `https` and `http` are accepted. Use `[]` to allow neither. |

## Sound

| `[sound]` | Default | Meaning |
| --- | --- | --- |
| `mode` | `"sender"` | `sender`, `urgency`, `off` |
| `volume` | `0.75` | 0–1, with 0 for silence |
| `on_replace` | `"changed"` | `never`, `always`, `changed`, `cooldown` |
| `cooldown_ms` | `2000` | Positive interval for cooldown |
| `low`, `normal`, `critical` | `""`, `"message-new-instant"`, `"dialog-warning"` | Sound-theme event names, empty to omit |
| `prefer` | `"sender"` | `sender` or `configured` in urgency mode. Choose `configured` to try the local file first. |
| `low_file`, `normal_file`, `critical_file` | `""` each | Local paths used in urgency mode, absolute or relative to `config.toml` |

See [Nightfall and sound](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound) for file requirements, priority and replacement behavior. The RC5 packages include all of these settings.

## Pending

| `[pending]` | Default | Meaning |
| --- | --- | --- |
| `persistent` | `false` | Save outstanding nontransient notifications |
| `recovery` | `"summary"` | `summary`, `silent`, `replay-critical` on startup |
| `max_age_hours`, `max_saved_items` | `168`, `1000` | Set either to zero to disable that bound |

Read [Pending and privacy](https://github.com/thamin-i/grelot/wiki/Pending-and-privacy) before enabling storage.

## Keyboard

`[keyboard]` accepts `default_target` and arrays of key names. Target choices are `newest-focused` (default), `oldest-focused`, `newest-global`, `oldest-global` and `highest-urgency`. Choose distinct bindings within the panel.

| Operation | Default keys | Operation | Default keys |
| --- | --- | --- | --- |
| `next` | `["j", "Down"]` | `previous` | `["k", "Up"]` |
| `next_control` | `["Tab"]` | `previous_control` | `["Shift+Tab"]` |
| `activate` | `["Enter"]` | `expand` | `["Space"]` |
| `dismiss` | `["Delete"]` | `exit` | `["Escape"]` |

## Limits

| `[limits]` | Default | Meaning |
| --- | --- | --- |
| `max_notifications` | `1000` | Maximum live count, positive |
| `max_payload_memory_mib` | `64` | Payload budget in MiB, positive |
| `reserved_critical_notifications` | `10` | Count reserved for critical alerts |
| `reserved_critical_memory_mib` | `2` | Payload budget reserved for critical alerts |

Each reserve must be nonnegative and strictly smaller than its corresponding total. These budgets differ from the visible stack and saved Pending limits. The payload budget does not bound the entire process’s memory.
