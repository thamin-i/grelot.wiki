Choose the smallest check that can reproduce your problem, then expand coverage. A successful unit test verifies a different layer from a working notification on a real i3 desktop.

## Fast local checks

From a [prepared Linux checkout](https://github.com/thamin-i/grelot/wiki/Build-from-source), with the Rust formatter and Clippy installed, run the relevant checks.

```sh
cargo fmt --all -- --check
cargo test --locked -p grelot-core
cargo test --locked -p grelot-config
cargo test --locked -p grelot-protocol
cargo test --locked -p grelotctl
cargo clippy --locked --workspace --all-targets -- -D warnings
```

Use `cargo test --locked -p grelot-core --test lifecycle` to narrow a lifecycle change to one suite. If the code needs X11, the bus, audio or an installed package, use an appropriate isolated environment below.

## Prepare Docker

Run from the root of the checkout with Docker running Linux containers. The build downloads base images and system packages. The two fetch steps fill separate Cargo caches.

```sh
scripts/images
scripts/linux debian fetch
scripts/linux ubuntu fetch
```

The wrapper mounts this checkout read-only at `/src`. Each distribution has its own persistent Cargo and build volume. Normal test commands run offline with no host display, D-Bus or audio socket mounted. Run the matching fetch step again after changing the lockfile.

On a Mac running Docker Desktop this is a way to exercise Linux tests. The desktop daemon still needs Linux, X11 and a session bus. For interactive testing, use a Linux guest with i3. An ARM test run cannot establish amd64 package compatibility.

## Run a focused integration test

Build the test helpers and executables for the same distribution before starting the private test session.

```sh
scripts/linux debian cargo build --locked --workspace --all-targets
scripts/linux debian scripts/session -k test_m04_text_focus_and_window_reuse --tb=short
```

Look for a passing selected test. The rest are deselected by design. Substitute `ubuntu` in both lines to check the second target. The session runner creates a private bus, virtual display and temporary home. Avoid running desktop integration tests directly in your everyday session.

## Validate both distributions

```sh
scripts/validate
```

This runs the [distribution checks](https://github.com/thamin-i/grelot/blob/main/scripts/check) on Debian 13 and Ubuntu 26.04 LTS. It checks dependency boundaries, builds and tests the workspace, runs Clippy, launches the private Python session and verifies the expected tests. It compares dependency inventories and registered variants. Each attempt gets its own `.local/runs/check.*` directory.

When a check fails, start with the first failing command in the distribution log. Compare the XML with [the expected probe list](https://github.com/thamin-i/grelot/blob/main/tests/probes.txt). If you deliberately add coverage, review the inventory changes in the same patch. Missing tests deserve investigation. A compiler version check can also require separate verification with Rust 1.85.1.

With `cargo-audit` installed, `scripts/audit` checks the Cargo lockfile separately. Review the system SQLite package on each distribution too.

## Validate packages and a release candidate

| Stage | Where to look | What it establishes |
| --- | --- | --- |
| Source archive | [scripts/source-release](https://github.com/thamin-i/grelot/blob/main/scripts/source-release) | The indexed Git tree, locked vendor directory and Cargo source configuration travel together |
| Native packages | [scripts/package](https://github.com/thamin-i/grelot/blob/main/scripts/package) | The selected amd64 build produces a matching daemon and CLI pair |
| Contents | [scripts/check-package-contents](https://github.com/thamin-i/grelot/blob/main/scripts/check-package-contents) | Exact package versions, installed paths, dependency split and absence of unexpected activation files |
| Installation | [scripts/installed-check](https://github.com/thamin-i/grelot/blob/main/scripts/installed-check) and [tests/packaging.py](https://github.com/thamin-i/grelot/blob/main/tests/packaging.py) | Fresh installation, runtime behavior and rollback in an isolated guest |
| Resilience | [Rehearsal](https://github.com/thamin-i/grelot/blob/main/tests/rehearsal.py) and [verification](https://github.com/thamin-i/grelot/blob/main/scripts/verify_rehearsal.py) | Timed workloads and complete records |
| Qualification | [Evidence reconciliation](https://github.com/thamin-i/grelot/blob/main/scripts/verify_qualification.py) | Candidate identity, inventory and reviewed outcomes for both distributions |

Pass a directory containing the locally built pair to `scripts/check-package-contents`. Use the original build filenames expected by the script. Release downloads have different names. The installed-package harness changes system packages and requires a disposable amd64 guest with the expected fixture user and tools. Keep it off your workstation.

## When a real desktop matters

Check the top and bottom corners with an i3 bar, unplug a monitor while a toast is visible, try fullscreen on just one output and confirm editing focus stays with the current app. Use a disposable guest for suspend and lock testing. Record the environment, action, expected result and observed result, including failures.

**Related** · [Build packages](https://github.com/thamin-i/grelot/wiki/Build-from-source) · [Contributing](https://github.com/thamin-i/grelot/wiki/Contributing) · [Architecture](https://github.com/thamin-i/grelot/wiki/Architecture)
