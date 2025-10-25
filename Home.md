# Vibranium

**Vibranium** is an Omarchy-like Arch Linux configuration focused on high performance and customization.
Built on Hyprland, Waybar, and rofi, it delivers a polished look right out of the box, with 24 themes included.
It’s not a distribution and never will be; we don’t call a set of configs a full operating system (looking at you, DHH).

**Vibranium** looks like a set of beautiful dotfiles, but under the hood it has a massive (10k+ lines of Bash) and complex architecture. It handles everything from an extensive array of user settings and their simple modification to inter-component communication within **Vibranium**.
The beauty of **Vibranium** is that almost anything you want to customize is accessible through a keyboard-driven menu: appearance, functionality, utilities, package management, app tweaks (yes, even that), and much more.
On top of that, **Vibranium** comes with custom [udev](https://github.com/shvedes/vibranium/tree/master/extras/udev/rules.d) rules, allowing notifications for events like AC connection/disconnection, USB stick insertion, and more.

From the above, it might seem like **Vibranium** is an overly bloated setup, but that’s not the case. Resource usage on a cold start is comparable to a typical Arch setup with a window manager. Speaking of bloat, **Vibranium** comes only with a basic, **essential** set of applications:

- [**Image viewer**](https://sr.ht/~exec64/imv/)
- [**File manager**](https://www.xfce.org/)
- [**Media player**](https://github.com/mpv-player/mpv)
- [**Archive manager**](https://gitlab.gnome.org/GNOME/file-roller)
- [**Document viewer**](https://pwmt.org/projects/zathura/)
- [**Terminal emulator**](https://github.com/ayosec/alacritty)

After installation, the set of applications will look something like [this](https://github.com/user-attachments/assets/521c1f5e-f9ae-4cb9-903a-b5b2b2d6eeca)

In addition to the GUI applications mentioned above, **Vibranium** includes basic functionality such as screenshotting, screen recording (which has a very reliable fallback mechanism and if it doesn’t work, the issue is likely with your system itself, hehe), power profiles, clipboard manager (with an emoji picker), color picker and more.

**Vibranium** comes with reasonable default settings and doesn’t dictate how you use your system: you can easily change keyboard shortcuts and general behavior to suit your workflow.

It’s practically impossible to break **Vibranium** (testing still ongoing). User settings come from multiple sources: global defaults and user-specific configurations, with user settings taking priority. If a user manually sets unsupported values (editing automatically generated configs manually is not recommended), **Vibranium** detects this and applies default values as a fallback.

# Installation

Before proceeding with the installation, it’s worth noting that **Vibranium** is still under active development, and some features may break or not work correctly. Currently, there is no update system, so the only way to update is via `git pull`.

It is recommended to install **Vibranium** on a clean Arch Linux setup with an empty `$HOME`. Installation on existing systems has not been tested and is not recommended, as the installer currently does not offer a backup option for existing configs.
Here’s what the installer does:

- Checks if `yay` is installed and installs it if missing
- Edits certain system files (e.g., `pacman.conf`, `makepkg.conf`)
- Copies custom pacman hooks and udev rules
- Applies custom sysctl parameters (values differ for Desktop vs. Laptop)
- Configures swap (depending on Desktop or Laptop)
- Detects the installed GPU and installs the appropriate drivers (note: NVIDIA is not supported yet)
- Installs all necessary packages, icons, and themes
- Generates default configuration files
- Configures systemd overrides for specific services and enables required systemd units

```bash
mkdir -p "$HOME/.local/share"; cd "$HOME/.local/share"
git clone https://github.com/shvedes/vibranium; cd vibranium
./install.sh
```

After installation and reboot, select `Hyprland (uwsm-managed)` and enter your password to start using **Vibranium**.

# To Do List

As mentioned above, the goal at this point is to implement the functionality. Personally, for me, everything is practically ready, but only testing and user requests will reveal what needs to be implemented. The current list includes (the list will be updated):

- Automatically configure Thunar when installing **Vibranium**, including custom actions
- Implement a simple configurable Parametric EQ based on the `libpipewire-module-parametric-equalizer` module for Pipewire
- Ability to use and save user wallpapers for each theme, not just those that come with **Vibranium**
- Perhaps a preconfigured shell config? For all variants (bash, zsh, fish)
- (**Low priority | Long term**) Go app that blocks suspend while a LAN IP is reachable
- (**Low priority | Long term**) Option to select a system profile during installation (gaming, work, coding, entertainment)
- (**Low priority | Long term**) Use one of the [Fausto-Korpsvart's](https://github.com/Fausto-Korpsvart) themes as a template for automatic generation of GTK themes
- (**Low priority | Long term**) Community themes, including theme generator
- (**Low priority | Long term**) Automatic BTRFS snapshots? (unconfirmed)
- (**Low priority | Long term**) Maybe an automatic setup of popular systems in QEMU? (Ubuntu, Fedora, Windows 10/11)