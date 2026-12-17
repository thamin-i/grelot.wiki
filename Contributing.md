A good first change starts with one observable behavior. Describe what you saw, what you expected and how someone else can reproduce it. [Search existing issues](https://github.com/thamin-i/grelot/issues) before opening a new one.

Check the [roadmap](https://github.com/thamin-i/grelot/wiki/Roadmap) before proposing a change. Bring open questions about behavior to [Ideas](https://github.com/thamin-i/grelot/discussions/categories/ideas) and link the discussion when you [file a feature request](https://github.com/thamin-i/grelot/issues/new?template=02-feature-request.yml). For installation and usage questions, [ask in Q&A](https://github.com/thamin-i/grelot/discussions/categories/q-a). [Report suspected vulnerabilities privately](https://github.com/thamin-i/grelot/blob/main/SECURITY.md).

## Pick a starting point

Browse [good first issues](https://github.com/thamin-i/grelot/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and [help wanted](https://github.com/thamin-i/grelot/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22). If neither list has a good fit, try one of these small changes.

| If you enjoy… | Try this | Where to start |
| --- | --- | --- |
| Helping new users | Follow the package guide in a clean i3 guest and report the first unclear step | [Installation](https://github.com/thamin-i/grelot/wiki/Install-the-packages) and [the packaged guide](https://github.com/thamin-i/grelot/blob/main/support/installation.md) |
| State machines | Reproduce an expiry, replacement or focus edge case | [Core tests](https://github.com/thamin-i/grelot/blob/main/crates/grelot-core/tests/lifecycle.rs) |
| Linux desktop UX | Check a long action label, link or progress bar at a different font size | [Presentation tests](https://github.com/thamin-i/grelot/blob/main/tests/test_presentation.py) |
| Developer tools | Improve an error case without changing the JSON contract | [CLI outcomes](https://github.com/thamin-i/grelot/blob/main/crates/grelotctl/tests/outcomes.rs) |
| Integration | Exercise a D-Bus sender, ownership change or control error | [Wire tests](https://github.com/thamin-i/grelot/blob/main/tests/test_wire.py) and [controls](https://github.com/thamin-i/grelot/blob/main/tests/test_control_runtime.py) |

## Set up a branch

For an external contribution, fork [Grelot](https://github.com/thamin-i/grelot) on GitHub. Replace `YOUR-ACCOUNT` with your account name. If you already have a checkout, check `git remote -v` and use your existing fork.

```sh
git clone https://github.com/YOUR-ACCOUNT/grelot.git
cd grelot
git remote add upstream https://github.com/thamin-i/grelot.git
git fetch upstream main
git switch -c fix-notification-example upstream/main
```

Choose a descriptive branch name. Use [the native build](https://github.com/thamin-i/grelot/wiki/Build-from-source) or [the Docker environment](https://github.com/thamin-i/grelot/wiki/Testing-and-packaging). Read [Architecture](https://github.com/thamin-i/grelot/wiki/Architecture) before moving code between crates.

## Work through a change

1. Reproduce the issue with synthetic inputs. For a bug, add a focused regression test and confirm it fails for the expected reason.
2. Keep policy decisions in the lifecycle engine, wire conversions in the protocol crate, settings validation in the configuration crate and desktop operations in the daemon.
3. Run the focused test again, then the relevant integration checks. For UI changes, show how you checked the result, including one edge case.
4. Update examples and documentation when behavior changes. For changes to settings, compare the [schema](https://github.com/thamin-i/grelot/blob/main/crates/grelot-config/src/model.rs), [defaults](https://github.com/thamin-i/grelot/blob/main/tests/fixtures/defaults.toml), [settings inventory](https://github.com/thamin-i/grelot/blob/main/tests/fixtures/settings.txt) and [test cases](https://github.com/thamin-i/grelot/blob/main/tests/cases.toml).
5. Check `git status --short` and `git diff --check`. Stage only intentional changes. Inspect `git diff --cached` and `git diff --cached --check` before committing.

Keep build products, local data and logs outside the patch. Use invented notification content for screenshots. Avoid sharing private hold IDs, local usernames and Pending databases.

## Open the pull request

After committing your change locally, push your topic branch to your fork with `git push -u origin HEAD`. [Open a pull request](https://github.com/thamin-i/grelot/compare) against `thamin-i/grelot` on `main`.

A useful description includes the behavior before and after, reproduction steps, tests run on each distribution and any untested cases. Flag compatibility changes to configuration, D-Bus, the CLI or saved data. For new dependencies, explain the need, Rust version impact and licensing.

## Correct the wiki

The wiki has a separate Git history. For a correction, [use the documentation form](https://github.com/thamin-i/grelot/issues/new?template=03-documentation.yml) with the page URL, affected build and proposed wording. Maintainers with wiki access can clone it separately.

```sh
git clone https://github.com/thamin-i/grelot.wiki.git
cd grelot.wiki
git status -sb
```

Check internal links, `_Sidebar.md` and `_Footer.md` when renaming a page. Keep linked README destinations stable. Verify commands against the release they describe and label differences on `main`.

**Next → [Testing and packaging](https://github.com/thamin-i/grelot/wiki/Testing-and-packaging)** · [Project license](https://github.com/thamin-i/grelot/blob/main/LICENSE)
