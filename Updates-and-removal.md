**Before changing packages**, note how Grelot starts. Back up your configuration and keep the previous matching package pair until you have tested the replacement. In-memory Pending items may disappear when you stop the process.

## Upgrade

1. Check the [release notes](https://github.com/thamin-i/grelot/releases) for your version. Download both files for your system and verify them against that release’s checksum manifest.
2. Install both verified packages in one APT operation. See the [RC6 example](https://github.com/thamin-i/grelot/wiki/Install-the-packages) for the pattern.
3. If you have a configuration file, run `grelotctl config validate` with the new CLI.
4. Save your work and log out of i3, then log back in. With activation, send a notification to start the new daemon. Replacing the binary on disk leaves the running process on the previous build until it restarts.

```sh
dpkg-query -W grelot grelotctl
grelot --version
grelotctl --version
grelotctl status
grelotctl send "Upgrade check" "The new build is running."
```

**Moving from RC5 to RC6?** Install both packages and restart the daemon. You can keep your configuration, saved notifications and keyboard shortcuts.

**Moving from RC4 to RC6?** Your current settings still work. Sender mode remains the default. After restarting, [try the Nightfall chimes or choose your own files](https://github.com/thamin-i/grelot/wiki/Nightfall-and-sound#use-your-own-clips). Keep a copy of the RC4 configuration for rollback.

For a source build with the same package version as an installed release, review the [reinstall instructions](https://github.com/thamin-i/grelot/wiki/Build-from-source). Record the commit you built.

## Roll back to an earlier pair

Stop Grelot cleanly using the mechanism that started it. Disable automatic startup temporarily if it would relaunch the daemon. Restore the configuration supported by the older version. For [RC4](https://github.com/thamin-i/grelot/releases/tag/v1.0.0-rc.4), remove `prefer`, `low_file`, `normal_file` and `critical_file` from `[sound]`.

Verify the older pair. Run `sudo apt install --allow-downgrades` with the two exact local paths, each beginning with `./`. Review the proposed changes. Validate your configuration, restore your chosen startup method and repeat the checks above.

Leave the current Pending database in place. If a build encounters an unsupported schema, it can use memory while preserving the database. Returning to a compatible version avoids undoing later saves or purges by restoring a stale copy.

## Switch back to another provider

1. If you intend to erase saved notifications, review [Pending and privacy](https://github.com/thamin-i/grelot/wiki/Pending-and-privacy) while Grelot is still running.
2. Remove or comment out the Grelot startup line and any Grelot-specific key bindings. If you installed the activation file, remove only that user entry after verifying its contents.
3. Stop Grelot or log out after saving your work. Restore your previous provider’s startup configuration. Start it, then check the [service owner](https://github.com/thamin-i/grelot/wiki/Start-Grelot-in-i3#check-for-another-provider).
4. Test delivery through the restored provider with `notify-send "Provider restored"` from `libnotify-bin`.

## Remove the packages

If you want to keep the CLI as a standalone sender, remove only `grelot`. To remove both programs, review and accept the changes proposed by APT.

```sh
sudo apt remove grelot grelotctl
```

APT leaves your personal configuration and [saved Pending data](https://github.com/thamin-i/grelot/wiki/Pending-and-privacy) in your home directory. You can restore the packages later with the [installation guide](https://github.com/thamin-i/grelot/wiki/Install-the-packages).
