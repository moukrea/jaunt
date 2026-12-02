# jaunt

This repository serves jaunt's update information and installers at [moukrea.github.io/jaunt](https://moukrea.github.io/jaunt/) (jaunt runs as a desktop or Android app, not in a browser) and its downloads on the [releases](https://github.com/moukrea/jaunt/releases) page: the host installer and packages, the desktop app and the Android APK. The source code is private until the end of Early Access, when it will be published under the same license: the workflows here build jaunt from it and publish the result. The one part published now is [`lgpl/jaunt-emulator`](lgpl/jaunt-emulator), the terminal emulator of jaunt's Rust host, a port of pyte under the GNU Lesser General Public License 3.0 or later (its own license files are in that folder), built as a shared library that a user may replace with a build of that source. jaunt is a preview for invited testers and is not supported: there is no warranty, no support, and issues and pull requests are not accepted here. See [SECURITY.md](SECURITY.md) for the security model. jaunt is licensed under the GNU Affero General Public License v3.0 only ([LICENSE](LICENSE)); earlier versions keep the license they were released under.

## Uninstall jaunt

jaunt has no uninstall button yet: these are the steps for what it installs today. A machine runs the host; a device (computer or phone) runs the app. Remove each part where it is installed.

### Before you remove anything

- **Removing a machine:** on each device paired with it, open that machine's settings in the app and choose **Forget this machine**.
- **Removing a device:** on each machine it was paired with, run `jaunt devices`, then `jaunt revoke <id>` with that device's id, so that the machine no longer accepts its key.
- **Desktop app, "Web addresses without :4443":** if you turned this setting on, turn it off in the app's settings first. Removing the app does not undo it.
- **Windows, remote desktop:** if you installed jaunt's virtual display driver, run `jaunt remote-desktop driver uninstall` while the host is still installed. Windows asks for an administrator's approval.

### The host on Linux or macOS

```bash
jaunt service uninstall
jaunt stop
rm -rf ~/.local/share/jaunt ~/.local/bin/jaunt
```

- `jaunt service uninstall` stops the host and removes the user service that starts it: systemd's `jaunt.service` on Linux, `~/Library/LaunchAgents/dev.jaunt.host.plist` on macOS. It also puts Claude Code's own status line back in place of jaunt's.
- On Linux, also remove the folder `~/.config/systemd/user/jaunt.service.d` if it is there.
- `~/.local/share/jaunt` holds the host's programs and its state: its identity, its pairings, its history and the files sent to it. Once it is deleted, they cannot be recovered.
- If your system had no `uv`, the installer put one in `~/.local/bin/uv`. Remove it only if nothing else uses it.
- If you installed with `jaunt_STATE`, `jaunt_PREFIX` or `jaunt_BIN_DIR` set, remove those folders instead.

### The host on Windows

In PowerShell:

```powershell
jaunt service uninstall
jaunt stop
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\jaunt"
```

- `jaunt service uninstall` removes the scheduled task "jaunt host" that starts the host when you log in, and puts Claude Code's own status line back.
- `%LOCALAPPDATA%\jaunt` holds the host's programs and its state: its identity, its pairings, its history and the files sent to it.
- The installer added `%LOCALAPPDATA%\jaunt\bin` to your user `Path`. You can remove that entry in Windows' environment variables settings.

### The desktop app

- **Windows:** Settings > Apps > Installed apps > jaunt > Uninstall. This removes `%LOCALAPPDATA%\Programs\jaunt`. The app's data, `%LOCALAPPDATA%\dev.jaunt.desktop`, stays unless you delete it yourself.
- **Linux, installed in your account** (the default):

  ```bash
  rm -rf ~/.local/share/jaunt-desktop ~/.local/share/applications/dev.jaunt.desktop.desktop ~/.local/share/dev.jaunt.desktop
  ```

- **Linux, installed as a system package** (Ubuntu with its default security policy, for example): `sudo apt remove jaunt-desktop` or `sudo dnf remove jaunt-desktop`. The app's data stays in `~/.local/share/dev.jaunt.desktop`.
- **macOS:** move `jaunt.app` from `~/Applications` (or `/Applications`) to the Trash. Its data is in the folders named `dev.jaunt.desktop` under `~/Library`.

### The Android app

Long-press jaunt, then App info > Uninstall. This deletes the app's data and its pairing keys.

### iPhone and iPad

There is no jaunt app for iPhone or iPad.
