
# Advanced

Who would be surprised by the basic settings, right? Lets go straight to the point.

## Hyprland

> ***Vibranium Menu > Vibranium Settings > Configure Vibranium > Hyprland***

Hyprland is known for its customization and number of options. 
Of course, you can cover them all, but I think it's pointless. 
Anyway, you can configure quite a few aspects of Hyprland, starting with the appearance (of course) 
and ending with really useful features that you would want to change on a new install anyway.

### Input

You can configure basic input options. This includes keyboard settings (no layout at the moment), cursor, mouse, and touchpad:

- **Keyboard repeat delay** (see note below)
- **Keyboard repeat rate** (see note below)
- **Mouse acceleration**
- **Mouse sensitivity**
- **Hide cursor after N seconds of inactivity**
- **Hide cursor on key press**
- **Natural scrolling**
- **Touchpad options** (see note below)

> [!NOTE] 
> **Repeat Delay**
>
> Determines how long you need to hold down a key before it starts repeating.  
> A shorter delay makes key repeats begin faster, while a longer delay prevents accidental repeats.

> [!NOTE]
> **Repeat Rate**
>
> Controls how quickly a key repeats after the delay.  
> A higher rate means characters will appear faster when holding a key down, useful for navigation or text editing.

> [!NOTE]
> **Touchpad Options**
>
> Vibranium automatically detects the touchpad and displays the corresponding menu only when it is present.  
> If you are configuring the touchpad on a laptop, do not confuse the settings from the main menu with the touchpad submenu.  
> The options from the main menu apply to an external mouse.

### Appearance

When it comes to appearance, you can customize:

- **Active / Inactive window opacity**
- **Whether to dim inactive window**
- **Shadow around window border**
- **Animations**
    - **Animation style**
        - **Default**
        - **Slide**
        - **Expressive** (MDE)
- **Border radius** (roundness)
- **Blur**
    - **Toggle on/off**
    - **Radius**
    - **Strenght**
    - **Brightness**
    - **Saturation**
    - **Contrast**
- **Border size**
- **Gaps in/out**
    - **Smart gaps** (see note below)

> [!NOTE]
> **Smart Gaps**
>
> *Smart Gaps* automatically remove outer gaps when only one window is open on a workspace.  
> This helps maximize screen space while keeping your layout clean when multiple windows are open.

### Advanced

Here you can configure more low-level settings, which you will most likely not touch unless necessary:

- **Variable Refresh Rate** (see note below)
- **Variable Frame Rate** (see note below)
- **Hyprland's config auto reload**
- **Middle click paste**
- **Direct scanout** (see note below)

> [!NOTE]
> **Variable Refresh Rate**
>
> Enables adaptive refresh rate for supported monitors.
> This allows the display to dynamically match its refresh rate to the current frame rate, 
> reducing tearing and stuttering during gameplay or video playback.

> [!NOTE]
> **Variable Frame Rate**
>
> Allows applications to render at changing frame rates rather than a fixed one. 
> This can improve performance and reduce resource usage, but may cause inconsistencies when recording or streaming.

> [!NOTE]
> **Direct Scanout**
>
> Lets a fullscreen window bypass the compositor entirely, sending its contents directly to the display.  
> This reduces latency and improves performance, especially for games or video playback, 
> but may cause minor visual artifacts. Disable if that's the case.

For more information, see [Hyprland Wiki](wiki.hypr.land).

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

This is an interesting one. It controls whether to use OSD **globally**. Let me explain.

Some parts of Vibranium let you choose how to show visual feedback: either a normal notification or the OSD.  
Those are local settings. For example, you might want the OSD for volume changes but a regular notification for brightness.  

The global OSD setting here overrides all of that.
If you turn off OSD globally, it will be disabled everywhere, no matter what the local settings say.

You can also set the height of the progress bar inside the OSD. I don't know why, lol.

### Show Wallpaper

Self-explanatory.

### Show Status Bar (Waybar)

Self-explanatory.

### Terminal Transparency

Self-explanatory.

### Confirm To Kill

If you’ve used KDE, you might know the window killing feature (used when a window stops responding).  
This works the same way.

When enabled, you can trigger it with a shortcut. Vibranium then remembers the PID of the active window and starts a
3-second timer to confirm the action. During this time, the Waybar module shows that kill mode is active.  

If you press the shortcut again within 3 seconds, the active window will be killed. If you don’t, the action is canceled.  
If another window kill is already in progress, the action is also canceled.

You can disable the double confirmation, but be careful - this makes it very easy to close a window by accident.

### Blur Lockscreen

At first, it might look like a simple `sed` wrapper that edits Hyprlock settings - but it’s not.  
Vibranium actually applies a blur or dim effect to each wallpaper in the active theme and caches them.  
It may sound like a pointless waste of disk space, but there’s a reason for it.

Hyprlock normally applies its visual effects to the background in real time.  
On older or weaker machines, this can take a moment, causing a short delay before the lock screen appears  
(on my laptop, it can take up to a few seconds when using the powersave profile).  

Sure, Hyprlock can show the lock screen instantly, but it uses a plain black background until the image is processed - which isn’t exactly pretty.  

When this option is enabled, Vibranium automatically caches all processed backgrounds for the current theme and applies them directly to Hyprlock.  
When disabled, the same caching process is used, but instead of a blur effect, a simple dim effect is applied.

You can choose the strength of the blur/dim effect.

### Pause Music On Lock

The name of the option speaks for itself. When you lock the screen and music is playing, it is paused until you unlock the screen.

### Power Menu Style

By default, Vibranium uses the same rofi menu for power options as it does for generating other menus. However, if you want, you can change to another type that uses wlogout to draw a full-screen fancy menu. This is purely an aesthetic option.

### Welcome Notification

Purely aesthetic function. When you unlock the screen, a small welcome notification will be displayed. Disabled by default.

### Copy To Clipboard

When any action is performed on files, this option determines whether to copy the final result to the clipboard. This includes:

- **A recorded video**
- **A taken screenshot**
- **A downscaled video**
- *you name it*

### App Launcher

Here you can configure:

- **Whether to show application icons**
- **Whether to use auto select** (see note below)
- **Whether to open at session start**

> [!NOTE]
> **Auto Select**
>
> When Auto Select is true, the filtering logic will work in such a way that if only one entry remains after filtering,
> it will be selected automatically. This can greatly speed up navigation through the menu/app launcher, but may seem unusual at first.

### Power Profile

You can configure:

- **Whether to show visual feedback on power profile change**
- **Whether to show OSD**
- **Respect power profile** (see note below)

> [!NOTE]
> **Respect Power Profile**
>
> This is a rather interesting option. When it is true, processes such as wallpaper caching (see above),
> some compositor effects (e.g. blur), and others will be disabled/suspended when the current power profile is set to powersave. 

### Player Options

Have you ever used Spotify on Windows? Have you noticed how smoothly and pleasantly the sound fades when you play/pause? Personally, I like it, and I decided to implement it in Vibranium. And not just for Spotify, but for all players, **including MPD**!

Here you can enable/disable the fade effect and fine-tune its duration. Keep in mind that the slower the effect, the more CPU resources it will require. It's a negligible, insignificant load, but if battery life is important to you, it's better to speed up the effect or turn it off altogether.

### Video Downscale Use GPU

The built-in downscaler allows you to use the GPU for a) resource savings b) execution speed. Disabled by default.

### Screen / Border Flash

I already mentioned this above. This is a global option (same principle as with OSD) for the flashing effect that is applied to:

- **the entire screen**
- **window frames**

The latter is only applied when you take a screenshot of a window.
You can toggle on/off both effects and adjust their speed.

### Notifications

There isn't much here. Here you can set the time that notifications will remain on the screen, as well as the height of the progress bar.
