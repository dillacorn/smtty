# smtty

A ~~minimal~~ TTY “Steam Machine” launcher for Steam Big Picture in Gamescope, with monitor selection, saved user profiles and configurable internal resolution (including 4:3/16:10 stretch).

<!-- Replace this placeholder with the GIF preview when available:
<img src="./smtty_preview.gif" alt="smtty launcher preview" width="700">
-->

*GIF preview coming soon.*

## Install and update

[![Releases](https://img.shields.io/badge/Releases-GitHub-blue)](https://github.com/dillacorn/smtty/releases)

### Arch Linux / AUR

```bash
paru -S smtty
# or
yay -S smtty
```

### Manual user-local install

Requires Steam, Gamescope and Git.

```bash
git clone https://github.com/dillacorn/smtty.git
cd smtty
chmod +x smtty-installer
./smtty-installer
```

Run `smtty` after installation. The default installation directory is `~/.local/bin` (must be on PATH). For manual installations, run `smtty-update` to update from main; AUR users update through their package manager.

## Uninstall

AUR: `paru -Rns smtty` or `yay -Rns smtty`.

Manual: run `./smtty-installer` from your clone and choose `[2] Uninstall smtty`. Alternatively, remove the manually installed files:

```bash
rm -f ~/.local/bin/smtty ~/.local/bin/smtty-update
```

Profiles and settings are stored in `~/.config/smtty`. Keep them unless you intentionally want a complete reset; the installer offers optional removal.

## Important

- Steam must not already be running in another session.
- Enable **GPU accelerated rendering in web views** in Steam to prevent notifications from covering the screen with a black image in Gamescope.

### Stretched resolution cursor quirk

On my setup, games using stretched/custom resolutions can fail to re-grab raw mouse input after closing the Steam Big Picture overlay with the mouse still. Native 1:1 sessions are unaffected by this observed issue.

Workaround: jiggle the mouse while opening and closing the overlay. [Gamescope issue #2042](https://github.com/ValveSoftware/gamescope/issues/2042).

### Overlay limitations

Clipboard integration is one-way in my Gamescope setup: Gamescope to desktop, not desktop to Gamescope. For messaging, use [Steam Chat](https://steamcommunity.com/chat) in a desktop browser. Example launcher: [firefox-steam-chat.desktop](https://github.com/dillacorn/awtarchy/blob/main/local/share/applications/firefox-steam-chat.desktop).

## Discussion

I'm looking for testers on different hardware. [Welcome to smtty Discussions](https://github.com/dillacorn/smtty/discussions/7).

My earlier Hyprland setup: [Steam_Launch_Options_Wayland_Hyprland.md](https://github.com/dillacorn/awtarchy/blob/main/extra_notes/Steam_Launch_Options_Wayland_Hyprland.md).

## Development

Requires Bash, Git, ShellCheck and standard Linux utilities.

```bash
bash tests/validate.sh
```

CI checks syntax and regression behavior, not live Steam/Gamescope/DRM sessions. See [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE). Local, open-source utility: no hosted service or user data collection. Users are responsible for complying with applicable laws.

## Donate

Built and maintained out of passion. Always FOSS. Donations appreciated.  
[Donate via PayPal](https://www.paypal.com/donate/?business=XSNV4QP8JFY9Y&no_recurring=0&item_name=Built+and+maintained+out+of+passion.+Always+FOSS.+Donations+appreciated.+%28smtty%2C+MicLockTray%2C+awtarchy%29&currency_code=USD)
