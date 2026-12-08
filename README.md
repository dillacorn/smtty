# smtty

A ~~minimal~~ TTY “Steam Machine” launcher that runs Steam Big Picture inside Gamescope on a chosen monitor, with per-user saved settings and configurable internal resolution (including 4:3/16:10 stretch).


## Install

**Latest release:** [v14.0 release notes and installation](https://github.com/dillacorn/smtty/releases/tag/14.0)

### Arch Linux / AUR

```bash
paru -S smtty
# or
yay -S smtty
```

### Manual user-local install

```bash
git clone https://github.com/dillacorn/smtty.git
cd smtty
chmod +x smtty-installer
./smtty-installer
```

The installer uses `~/.local/bin` by default. Run `smtty` after installation. Steam and Gamescope must already be installed.

## Uninstall

### Arch Linux / AUR

```bash
paru -Rns smtty
# or
yay -Rns smtty
```

### Manual user-local uninstall

From the cloned repository, run the installer again:

```bash
cd ~/smtty
./smtty-installer
```

Choose `[2] Uninstall smtty`.

To remove the user-local installation directly instead:

```bash
rm -f ~/.local/bin/smtty ~/.local/bin/smtty-update
```

Your profiles and settings remain in `~/.config/smtty`. Remove them only when you intentionally want a complete reset:

```bash
rm -rf ~/.config/smtty
```


## Discussions and testers wanted
I’m actively looking for testers, especially on hardware different from mine.  
Use Discussions for hardware-specific quirks, tuning, and “is this a bug or my setup?” debugging.

Start here: [Welcome to "smtty" Discussions](https://github.com/dillacorn/smtty/discussions/7)

# **IMPORTANT:**

- **Steam cannot be running in any other session or smtty will fail.**

- **Make sure “Enable GPU accelerated rendering in web views” is enabled in Steam, or Steam notifications can cover the entire screen with a black image when running under gamescope.**

### Steam Big Picture overlay cursor quirk (stretched resolutions only)

* This issue only shows up when running a **stretched/custom aspect** session (4:3, 16:10, etc.), not native 1:1 inner=outer sessions.
* On my setup, the game only consistently re-grabs **raw mouse input** if the mouse is **moving while I close the Steam Big Picture overlay**.
* If I close the overlay with the mouse perfectly still, the game often fails to re-grab the cursor and the **camera/aim can feel stuck or pinned to an edge**.
* Current workaround: **jiggle the mouse while opening and closing the Steam Big Picture overlay** so the game can re-grab the cursor.

I made an issue on this https://github.com/ValveSoftware/gamescope/issues/2042

### Overlay limitations

- When running gamescope, clipboard integration with the desktop session is one-way: you can copy from the gamescope session to the desktop, but you cannot copy from the desktop into the gamescope session (no desktop → gamescope paste).
- For Steam messaging, use a browser on your normal desktop session and open:  
  <https://steamcommunity.com/chat>
- For convenience, you can create a dedicated Steam Chat launcher. Example `.desktop` file (Firefox profile) in my awtarchy repo:  
  [`firefox-steam-chat.desktop`](https://github.com/dillacorn/awtarchy/blob/main/local/share/applications/firefox-steam-chat.desktop)

# **Demonstration Video**

<img src="smtty_yt_image.png" alt="smtty demonstration thumbnail" width="420">

Watch the demonstration video: (already outdated...lol)    
https://www.youtube.com/watch?v=r8dZZAY5GDE

## Hyprland:

#### Learn about what I did in [Hyprland](https://github.com/hyprwm/Hyprland) before using smtty+gamescope -> [Steam_Launch_Options_Wayland_Hyprland](https://github.com/dillacorn/awtarchy/blob/main/extra_notes/Steam_Launch_Options_Wayland_Hyprland.md)

## Development checks

Run the same portable regression checks used by active CI from a repository clone on Linux. Requires Bash, Git, ShellCheck and standard Linux command-line utilities.

```bash
bash tests/validate.sh
```

These checks do not require a live Steam or Gamescope session. They do not replace hardware/runtime testing. Public source retains the test suite; CI orchestration is maintained separately.

## License
This project is licensed under the [MIT License](https://github.com/dillacorn/smtty/blob/main/LICENSE).

### Legal Notice
This project is a general-purpose open-source utility that runs locally on the
user’s system. It does not provide a hosted service and does not collect user
data. Users are responsible for complying with laws and regulations in their
own jurisdiction when using this software.

## ☕ Donate

Built and maintained out of passion. Always FOSS. Donations appreciated.  
[Donate via PayPal](https://www.paypal.com/donate/?business=XSNV4QP8JFY9Y&no_recurring=0&item_name=Built+and+maintained+out+of+passion.+Always+FOSS.+Donations+appreciated.+%28smtty%2C+MicLockTray%2C+awtarchy%29&currency_code=USD)
