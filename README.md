**pro-gate is retired.** We no longer develop it, and we don't recommend installing it.

This repository keeps the history and releases up to v0.65.2. Later versions, up
to v0.70.0, came out of [StartupBros-com/hov-stack](https://github.com/StartupBros-com/hov-stack),
and [their source is still there](https://github.com/StartupBros-com/hov-stack/tree/pro-gate--v0.70.0/plugins/pro-gate).

## Removing it

Uninstall the plugin:

```
claude plugin uninstall pro-gate@hov
```

pro-gate could also install services that keep running after the plugin is gone.

On Linux with systemd, this turns them off. Skip any that systemctl says don't
exist:

```
sudo systemctl disable --now pro-gate-autoupdate.timer
sudo systemctl disable --now pro-review-daemon.service
sudo systemctl disable --now oracle-chrome.service
```

On a Mac:

```
launchctl unload ~/Library/LaunchAgents/com.pro-gate.review-daemon.plist
rm ~/Library/LaunchAgents/com.pro-gate.review-daemon.plist
```

What's left is in two folders:

- `~/.pro-review-daemon`: the program, its settings and your past reviews. Copy out
  any reviews you want before you delete it.
- `~/.oracle`: the browser profile it signed in with, so deleting it also removes
  that sign-in from your machine. The separate `oracle` command-line tool uses the
  same folder, so keep it if you still use that.
