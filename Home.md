# Vibranium

> There's no special meaning behind the project name. I just liked the way it sounded.

**Vibranium** is an Arch Linux configuration, which aims to provide beautiful-looking set of configs and themes,
while being very customizable and very fast. It provides a set of overlay-based menus (rofi) where you can configure almost
every aspect of your typical desktop usage: appearance of the WM & status bar, general behavior, like package management
or how certain things work together.

Vibranium never tried to be an OS and never will. Vibranium **is** a set of dotfiles with a huge cherry on top.
I do not provide any ISO images and again, never will.

While the internal structure is pretty heavy and sometimes unreasonable complicated, Vibranium is lightweight by design, yet still very robust.
You won't find some useless services on startup, as well as unused services. For example, if you decide to completely disable OSD notifications -
the entire service will be disabled and not just suppresed.
By default, it comes with a minimial set of applications, which includes:

- [**Image viewer**](https://sr.ht/~exec64/imv/)
- [**File manager**](https://docs.xfce.org/xfce/thunar/start)
- [**Media player**](https://github.com/mpv-player/mpv)
- [**Archive manager**](https://github.com/mate-desktop/engrampa)
- [**Document / PDF / e-book / comic-book reader**](https://pwmt.org/projects/zathura/)
- [**Terminal emulator**](https://github.com/ayosec/alacritty)
- [**Image Annotator**](https://github.com/Satty-org/Satty)

> [!NOTE]
> Note that we're using a fork of alacritty with sixel support,
> so your favourite TUI file manager will render image previews properly

After installation, the set of applications will look something like [this](https://github.com/user-attachments/assets/521c1f5e-f9ae-4cb9-903a-b5b2b2d6eeca)

In addition to the GUI applications mentioned above, Vibranium includes basic functionality such as screenshotting,
screen recording, power profiles, clipboard manager, emoji picker, color picker and much, much more. All by default, OOTB.

Vibranium comes with reasonable default settings and doesn’t dictate how you use your system: you can easily change keyboard shortcuts and general behavior to suit your workflow.

It’s practically impossible to break Vibranium (testing still ongoing).
All available options come from multiple sources: global defaults and user-specific configurations, with user settings taking priority.
If a user manually sets unsupported values (editing automatically generated configs manually not recommended), Vibranium detects this and applies default values as a fallback.

# Installation

It is recommended to install Vibranium on a clean Arch Linux setup with an empty `$HOME`.
Installation on existing systems has not been tested and is not recommended, as the installer currently does not offer a backup option for existing configs.
Here’s what the installer does:

- Checks if `yay` is installed and installs it if missing
- Edits certain system files (e.g., `pacman.conf`, `makepkg.conf`)
- Copies custom pacman hooks and udev rules
- Applies custom sysctl parameters (values differ for Desktop vs. Laptop)
- Configures swap (values differ for Desktop vs. Laptop)
- Detects the installed GPU and installs the appropriate drivers (testing needed)
- Installs all necessary packages
- Copies the default configuration files
- Configures systemd overrides for specific services and enables required systemd units

```bash
curl -fsSL https://raw.githubusercontent.com/shvedes/vibranium/master/install.sh | bash
```

After installation and reboot, make sure you chose `Hyprland (uwsm-managed)`.

# To Do

As mentioned above, the goal at this point is to implement the functionality. Personally, for me, everything is practically ready, but only testing and user requests will reveal what needs to be implemented. The current list includes (the list will be updated):

### Current List

- ~~Ability to use and save user wallpapers for each theme, not just those that come with **Vibranium**~~ Done
- ~~Automatically configure Thunar when installing **Vibranium**, including custom actions~~ Done
- ~~Perhaps a preconfigured shell config? For all variants (bash, zsh, fish)~~ Done (fish)
- ~~Personalized / Interactive installer. Allow user to choose:~~ Not planned anymore
    - ~~Automated installation (minimal) / Guided~~
    - ~~If Guided, go through:~~
        - ~~Profile: gaming/workstation/coding/default~~
        - ~~Allow to choose whether to modify sysctl options~~
        - ~~*You name it <sup>(PRs are welcome)</sup>*~~
- ~~Universal function for generating config menu entries with auto-calculated spacing for clean ":" alignment~~ Done
- ~~Refactor entire installation logic; make the `install.sh` simpler~~ Done

### Long-term / Low Priority

- \[**low priority**\] A Go app that blocks suspend while a LAN IP is reachable (sleep inhibitor)
- ~~\[**low priority**\] Use one of the [Fausto-Korpsvart's](https://github.com/Fausto-Korpsvart) themes as a template for automatic GTK Theme generation~~ Done via template mechanism

## Credits

Thank you [Omarchy](https://github.com/basecamp/omarchy/) team & contributors for inspiration and learning reference.

Thank you [Gracile](https://www.gracile.jp/) for your amazing wallpapers that became the base walls for the Nightfox family themes.
I personally really, really, really like them. This visual style is baked into my soul. Thank you.
