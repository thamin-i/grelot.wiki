Choose a **development build** to edit and test code. Choose a **package build** to install it through APT. The release archive also supports an **offline build** once the system dependencies are installed. For an ordinary installation, [download the packages](https://github.com/thamin-i/grelot/wiki/Install-the-packages).

## Prepare the machine

Use Debian 13 or Ubuntu 26.04 LTS on amd64 for packaging. Grelot uses Rust 2024 and requires Rust 1.85.1 or later. These tools cover both build paths. Docker is optional for building on Linux.

```sh
sudo apt update
sudo apt install git ca-certificates build-essential debhelper dpkg-dev fakeroot \
  pkg-config python3 rustc cargo libgtk-4-dev libpulse-dev libsqlite3-dev libseccomp-dev
```

```sh
git clone https://github.com/thamin-i/grelot.git
cd grelot
rustc --version
cargo --version
dpkg-checkbuilddeps
git rev-parse --short HEAD
```

The default branch includes changes since the last release. For the published source revision, start from a clean clone and run `git switch --detach v1.0.0-rc.4` before building. Use a branch for edits.

## Development build

From the repository root, build both programs with one toolchain.

```sh
cargo build --locked -p grelot -p grelotctl
target/debug/grelot --version
target/debug/grelotctl --version
```

Run `target/debug/grelot` as your desktop user in an i3 session with the [notification service free](https://github.com/thamin-i/grelot/wiki/Start-Grelot-in-i3#check-for-another-provider). Leave the terminal open. From a second terminal in the same checkout and session, try the matching CLI.

```sh
target/debug/grelotctl status
target/debug/grelotctl send "Development build" "Try right-clicking this notification."
```

Use Ctrl+C in the daemon terminal when finished. If your daily desktop already runs a notification provider, [use the isolated test environment](https://github.com/thamin-i/grelot/wiki/Testing-and-packaging) instead.

The development control service is `io.github.grelot_development.Grelot.Control1`. Packages use `io.github.thamin_i.Grelot.Control1`. A mixed pair can deliver a message and still fail `status`. If overriding `GRELOT_CONTROL_OWNER`, supply the same value at build time to both programs. Match the activation template and lock wrapper too.

## Build and install packages

Do this on the distribution where the packages will run. This recipe builds from **the Git index**. A clean checkout is simplest. Unstaged edits and untracked files stay out. Review `git status --short` and `git diff --cached` before proceeding.

```sh
(
  set -e
  mkdir -p .local
  dist=$(mktemp -d "$PWD/.local/packages.XXXXXXXX")
  cargo vendor --locked --versioned-dirs "$dist/vendor" >/dev/null
  archive=$(scripts/source-release "$dist/vendor" "$dist")
  scripts/package "$dist/$archive" "$dist"
  version=$(dpkg-parsechangelog --show-field Version)
  printf 'Packages in %s\n' "$dist"
  sudo apt install "$dist/grelotctl_${version}_amd64.deb" "$dist/grelot_${version}_amd64.deb"
)
```

Only the installation needs elevated privileges. The build directory also contains vendored dependencies, a source archive and build metadata. Locally built names use the version from `debian/changelog`. The public release adds distribution labels to the download filenames.

If APT reports that the **same version is already installed**, compare the sources first. To replace it intentionally, enter the newly printed package directory and install that exact pair with `sudo apt install --reinstall` and both local `./…deb` paths. Keep a copy of the previous pair for rollback. Restart the running daemon and [check delivery](https://github.com/thamin-i/grelot/wiki/Start-Grelot-in-i3).

## Build offline from RC4

Download the [vendored RC4 archive](https://github.com/thamin-i/grelot/releases/download/v1.0.0-rc.4/grelot-1.0.0-rc.4.tar.gz) and [download manifest](https://github.com/thamin-i/grelot/releases/download/v1.0.0-rc.4/SHA256SUMS.downloads). GitHub’s automatically generated source archives omit the vendor directory. Transfer the verified archive to a clean build directory on the prepared target.

```sh
grep -F '  grelot-1.0.0-rc.4.tar.gz' SHA256SUMS.downloads | sha256sum -c - &&
tar -xzf grelot-1.0.0-rc.4.tar.gz &&
cd grelot-1.0.0-rc.4 &&
dpkg-checkbuilddeps &&
dpkg-buildpackage --build=binary -us -uc
```

The package pair appears in the parent directory. Cargo runs frozen through the packaging rules. APT still needs the required runtime libraries in its cache or an accessible repository.

**Next → [Work on a change](https://github.com/thamin-i/grelot/wiki/Contributing)** · [Tests and packaging](https://github.com/thamin-i/grelot/wiki/Testing-and-packaging) · [Roll back](https://github.com/thamin-i/grelot/wiki/Updates-and-removal)
