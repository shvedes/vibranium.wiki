
# Advanced

Who would be surprised by the basic settings, right? Lets go straight to the point.

## Hyprland

> ***Vibranium Menu > Settings > Hyprland***

Hyprland is known for its high level of customization and wide range of options.
While it’s possible to cover every setting, most users will find that unnecessary.
Vibranium allows you to configure many aspects of Hyprland, from appearance to practical features that are useful to adjust after a fresh install.

### Input

You can configure basic input options, including keyboard (layout not available yet), cursor, mouse, and touchpad settings:

- **Keyboard repeat delay** (see note below)
- **Keyboard repeat rate** (see note below)
- **Mouse acceleration**
- **Mouse sensitivity**
- **Hide cursor after N seconds of inactivity**
- **Hide cursor on key press**
- **Natural scrolling**
- **Touchpad options** (see tip below)
- **Keyboard layouts**

> [!NOTE]
> **Repeat Delay**
>
> Determines how long you need to hold down a key before it starts repeating.
> A shorter delay starts repeats faster, while a longer delay prevents accidental repeats.
>
> **Repeat Rate**
>
> Controls how quickly a key repeats after the delay.
> A higher rate makes characters appear faster when holding a key down, useful for navigation or text editing.

> [!TIP]
> **Touchpad Options**
>
> Vibranium automatically detects a touchpad and displays the corresponding menu only when one is present.
> On a laptop, do not confuse these settings with those in the main input menu; main menu options apply to an external mouse.

### Appearance

You can customize various aspects of Hyprland’s appearance:

- **General appearance**
- **Blur and its settings**
- **Shadow and its settings**
- **Animations**
    - **Animation style**
        - **Default** (Vibranium preset)
        - **Expressive** ([MDE](https://m3.material.io/))
        - **Omarchy**
        - **Akaito**
        - **Slide**
- **Gaps**
    - **Hyprland’s gaps options**
    - **Smart gaps** (see note below)

> [!NOTE]
> **Smart Gaps**
>
> *Smart Gaps* automatically remove outer gaps when only one window is open on a workspace.
> This maximizes screen space while keeping your layout clean when multiple windows are open.

### Advanced

This section allows you to configure more low-level settings, which you will generally not need to adjust unless necessary:

- **Variable Refresh Rate** (see note below)
- **Variable Frame Rate** (see note below)
- **Direct scanout** (see note below)
- **Hyprland config auto-reload**
- **Cursor zoom options**
- **Middle-click paste**
- **Window layout**

> [!NOTE]
> **Variable Refresh Rate**
>
> Enables adaptive refresh rate for supported monitors.
> This allows the display to dynamically match its refresh rate to the current frame rate, reducing tearing and stuttering during gameplay or video playback.

> [!NOTE]
> **Variable Frame Rate**
>
> Allows applications to render at changing frame rates rather than a fixed one.
> This can improve performance and reduce resource usage but may cause inconsistencies when recording or streaming.

> [!NOTE]
> **Direct Scanout**
>
> Lets a fullscreen window bypass the compositor entirely, sending its contents directly to the display.
> This reduces latency and improves performance, especially in games or video playback, but may produce minor visual artifacts. Disable if that occurs.

For more information, see the [Hyprland Wiki](https://wiki.hypr.land).

## General

### Now Playing

Vibranium has an optional, purely aesthetic feature that will display a notification showing the currently playing track after unlocking the screen.
You can customize it to your liking:

- **Toggle on/off**
- **Whether to show on lock screen**
- **Whether to include album art of the current track** (see note below)

> [!NOTE]
> **Album Art**
>
> In case of web-based player (e.g. Spotify) the album art will be downloaded from
> the web, which will take some time (it is highly depends on your network speed).
> If the player if offline (e.g. MPD) - action will be instant

### OSD

Controls whether on-screen display (OSD) is used for indicators such as volume or brightness changes.

### Show Wallpaper

Self-explanatory.

### Terminal Transparency

Self-explanatory.

### Confirm To Kill

If you’ve used KDE, you might be familiar with the window-killing feature for unresponsive windows.
Vibranium implements it in the same way.

When enabled, you can trigger it with a shortcut. Vibranium records the PID of the active window and starts a
3-second timer to confirm the action. During this time, the Waybar module indicates that kill mode is active.

Press the shortcut again within 3 seconds to kill the active window. If you don’t, the action is canceled.
If another window kill is already in progress, the action is also canceled.

You can disable the double confirmation, but use caution—doing so makes it easy to accidentally close a window.

### App Launcher

Here you can configure:

- **Show application icons**
- **Enable auto select** (see note below)
- **Open at session start**
- **Show PWAs** (disabled by default)
- **Search engine** (Google, DuckDuckGo, etc.)
- **Launcher theme**

> [!NOTE]
> **Auto Select**
>
> When Auto Select is enabled, the filtering logic will automatically select an entry if it is the only one remaining after filtering.
> This can significantly speed up navigation through the menu or app launcher, though it may feel unusual at first.

### Player Options

Have you ever used Spotify on Windows and noticed how smoothly the sound fades when you play or pause a track?
I enjoy this effect, so I implemented it in Vibranium — not just for Spotify, but for all players, **including MPD**!

Here you can enable or disable the fade effect and adjust its duration.
Keep in mind that slower fade effects use more CPU resources. The impact is minimal, but if battery life is a priority, consider speeding up the effect or turning it off entirely.

### Cursor Themes & Size

If you’ve ever manually configured a WM, you know how tedious setting up cursor themes can be.
With Vibranium, you can select cursor themes and sizes with minimal effort — no logouts or reboots required.
Simply install a cursor theme and choose it in the Vibranium settings.

### Default Browsers

You can select your preferred default browser just like a cursor theme — no need to deal with `xdg-settings`.

### Your Custom Wallpapers

Vibranium includes a selection of wallpapers for each theme, but you’re free to set your own per theme.
You can do this by right-clicking an image in the file manager or by using `vb-core-wallpaper <file>`.
Vibranium will set the wallpaper and remember it for each theme. If you delete a wallpaper, Vibranium provides a minimal but functional interface to manage this.
