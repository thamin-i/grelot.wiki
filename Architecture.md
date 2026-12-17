Start with one message. `grelotctl send "Build complete"` becomes a standard D-Bus request, a decision about lifetime and placement, and eventually a window. The same separation keeps a slow decoder or database operation away from the notification lifecycle.

## Follow a notification

1. **Send and decode.** [The CLI](https://github.com/thamin-i/grelot/blob/main/crates/grelotctl/src/send.rs) encodes `Notify` through the [protocol crate](https://github.com/thamin-i/grelot/blob/main/crates/grelot-protocol/src/notifications.rs). The daemon’s [service](https://github.com/thamin-i/grelot/blob/main/crates/grelot/src/runtime/service.rs) validates the message and converts it to a lifecycle event.
2. **Decide.** The [engine](https://github.com/thamin-i/grelot/blob/main/crates/grelot-core/src/engine.rs) evaluates identity, replacement, capacity, suppression and deadlines. It produces effects for the runtime. [Delivery](https://github.com/thamin-i/grelot/blob/main/crates/grelot-core/src/engine/delivery.rs) and [interaction](https://github.com/thamin-i/grelot/blob/main/crates/grelot-core/src/engine/interaction.rs) are good starting points.
3. **Present.** The UI context measures content with Pango, paints with Cairo and manages X11 windows. The [layout](https://github.com/thamin-i/grelot/blob/main/crates/grelot/src/runtime/layout.rs) and [geometry](https://github.com/thamin-i/grelot/blob/main/crates/grelot/src/runtime/geometry.rs) modules separate the contents of a toast from its destination. GTK 4 handles interactive panels.
4. **Complete work.** Decoded media, storage replies and UI acknowledgments arrive independently. Check the revision or generation before acting on a result. A new replacement can make an older result irrelevant.
5. **Respond.** A click, action, expiry or close is another event. The service routes the result back to the sender where required. Pending reflects the outstanding state.

## Where a change belongs

| Package | Responsibility | Useful first test |
| --- | --- | --- |
| [grelot-core](https://github.com/thamin-i/grelot/tree/main/crates/grelot-core) | Deterministic lifecycle, capacity, deadlines and effects. No external dependencies. | [Lifecycle tests](https://github.com/thamin-i/grelot/blob/main/crates/grelot-core/tests/lifecycle.rs) |
| [grelot-config](https://github.com/thamin-i/grelot/tree/main/crates/grelot-config) | Settings, XDG lookup, validation and application timing | [Settings tests](https://github.com/thamin-i/grelot/blob/main/crates/grelot-config/tests/settings.rs) |
| [grelot-protocol](https://github.com/thamin-i/grelot/tree/main/crates/grelot-protocol) | Wire types, error mappings and introspection | [Contract tests](https://github.com/thamin-i/grelot/blob/main/crates/grelot-protocol/tests/contracts.rs) |
| [grelot](https://github.com/thamin-i/grelot/tree/main/crates/grelot) | Service integration, display, input, media, storage and diagnostics | [Delivery tests](https://github.com/thamin-i/grelot/blob/main/tests/test_delivery.py) |
| [grelotctl](https://github.com/thamin-i/grelot/tree/main/crates/grelotctl) | Argument parsing, D-Bus client, text and JSON results | [CLI outcomes](https://github.com/thamin-i/grelot/blob/main/crates/grelotctl/tests/outcomes.rs) |

The daemon uses all three shared crates. The CLI uses configuration and protocol code. It stays independent of the daemon’s display, media and database libraries. [Boundary checks](https://github.com/thamin-i/grelot/blob/main/scripts/boundaries.py) inspect the actual Cargo graphs.

## Concurrency and failure cases

- The [main runtime](https://github.com/thamin-i/grelot/blob/main/crates/grelot/src/runtime/mod.rs) keeps X11 and GTK work on the UI context. A separate GLib context owns the bus and lifecycle engine. Communicate via typed messages. Avoid blocking either event loop.
- [Media processing](https://github.com/thamin-i/grelot/tree/main/crates/grelot/src/media) uses a restricted decoder subprocess. Replacement and suppression can invalidate pending work. Test completion after cancellation as well as successful decoding.
- [Storage](https://github.com/thamin-i/grelot/tree/main/crates/grelot/src/storage) manages optional saved Pending. Test failed writes, recovery, stale completion and purge independently of live delivery.
- [Reload](https://github.com/thamin-i/grelot/blob/main/crates/grelot/src/runtime/reload.rs) separates candidate validation from applying settings. Test both a valid transition and a rejected edit.
- [Diagnostics](https://github.com/thamin-i/grelot/blob/main/crates/grelot/src/diagnostics.rs) use typed events. Keep user text, audio paths and private hold identifiers out of diagnostics and test reports.

## A useful first investigation

Send two alerts with the same tag. Trace how the service selects a predecessor, which revision owns media, how the progress bar is updated, and what happens if a decode finishes late. Start with [the command-line example](https://github.com/thamin-i/grelot/wiki/Command-line) and [the media tests](https://github.com/thamin-i/grelot/blob/main/tests/test_media.py).

**Next → [Contribute a change](https://github.com/thamin-i/grelot/wiki/Contributing)** · [Run the tests](https://github.com/thamin-i/grelot/wiki/Testing-and-packaging)
