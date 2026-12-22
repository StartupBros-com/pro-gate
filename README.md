**pro-gate is retired.** We no longer develop it, and we don't recommend installing it.

This repository keeps the history and releases up to v0.65.2. Later versions, up
to v0.70.0, came out of [StartupBros-com/hov-stack](https://github.com/StartupBros-com/hov-stack),
and [their source is still there](https://github.com/StartupBros-com/hov-stack/tree/pro-gate--v0.70.0/plugins/pro-gate).

## Removing it

Run these commands in a terminal, not inside Claude Code.

### 1. Uninstall the plugin

```
claude plugin uninstall pro-gate@hov
```

### 2. Turn off what it left running

**On Linux, or Windows with WSL** (run these inside WSL). pro-gate could install
up to three services. If a line says the unit doesn't exist, you never had that
one, so carry on:

```
sudo systemctl disable --now pro-gate-autoupdate.timer
sudo systemctl disable --now pro-review-daemon.service
sudo systemctl disable --now oracle-chrome.service
sudo rm -f /etc/systemd/system/pro-gate-autoupdate.timer /etc/systemd/system/pro-gate-autoupdate.service
sudo rm -f /etc/systemd/system/pro-review-daemon.service /etc/systemd/system/oracle-chrome.service
sudo systemctl daemon-reload
```

Then restart the computer (or run `wsl --shutdown` from Windows). That also closes
the sign-in viewer if it was still open.

**On a Mac:**

- Quit the Chrome window you opened for pro-gate, if you use one.
- If you turned on the background reviewer, remove it:

  ```
  launchctl unload ~/Library/LaunchAgents/com.pro-gate.review-daemon.plist
  rm ~/Library/LaunchAgents/com.pro-gate.review-daemon.plist
  ```

- If you scheduled `pro-gate-autoupdate.sh` yourself, with cron or launchd, remove
  that too.

### 3. Delete its files

Look inside first, and copy out any reviews you want to keep.

- `~/.pro-review-daemon`: the program, its settings (which can include keys), logs,
  past reviews and copies of the code changes it reviewed.
- `~/.config/pro-gate`: a small consent file, only if you used the background reviewer.
- `~/.oracle`: its run records and, on most setups, the browser profile it signed in
  with. The separate `oracle` command-line tool uses the same folder, so keep it if
  you still use that.

The background reviewer could also clone the repositories it watched into `~/SITES`.
Those are ordinary clones, so check them for your own work before deleting any.
