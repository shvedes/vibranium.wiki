
Vibranium's goal is to provide a simple way to configure your desktop via rofi menus and minimize manual config editing.
However, for some advanced tasks like monitor configuration, custom keyborad shortcuts, window rules, etc you'll still
have to edit configs menually.

# The Basics

Lets start with the basics functions. This includes *night light* configuration, *idle timeouts*, *audio (volume)* settings,
*screenshot* options, builtin *screen recording* settings, *brightness* settings, and even the color picker configuration 
(although it isn't fully ready yet).
All options mentioned below are available in ***Vibranium Menu > Vibranium Settings > Configure Vibranium***

## Idle Timeouts

> ***Vibranium Menu > Vibranium Settings > Configure Vibranium > Idle***

You can configure how long it takes to lock your session and go to sleep.
The first option represents idle time until session lock.
The second option represents idle time until system sleep (suspend).

## Audio

> ***Vibranium Menu > Vibranium Settings > Configure Vibranium > Audio***

Sound settings are fairly simple, but Vibranium still gives you a few nice touches to play with.  
Here you can configure:

- **Volume change feedback** - show visual feedback when changing system volume.
- **Notification type** - choose between a plain notification (default) or an [OSD](https://en.wikipedia.org/wiki/On-screen_display) overlay.
- **Maximum volume limit** - extend the maximum volume beyond 100%, up to 150%.  
    - Technically, there’s no hard limit, but for the sake of your ears, 150% is the sensible maximum.
- **Audio feedback sounds** - enable short sound effects (similar to GNOME or KDE’s beeps and boops) when changing volume.  
    - You can pick whichever sound effect you prefer.
- **Volume change step** - defines how much the volume changes per adjustment.  
    - The default step is 5%, but you can set any value you like.

## Brightness

> ***Vibranium Menu > Vibranium Settings > Configure Vibranium > Brightness***

> [!TIP] If you're using an external monitor, you can change the brightness by pressing `SUPER + SHIFT + F10/F11`

You can even customize the brightness adjustment settings a little. In this section, you can choose:

- **Whether to use the DDC protocol** to adjust brightness on external monitors
- **Whether to use OSD feedback**
- **Brightness change step**

## Recording

> ***Vibranium Menu > Vibranium Settings > Configure Vibranium > Recording***

> [!TIP]
> You can start recording by activating the corresponding menu via `CTRL + ALT + R`

That’s my pride and joy right there. Vibranium includes a simple built-in screen recorder - specifically, `gpu-screen-recorder`.  
Recording settings are split into two menus: *Basic* and *Advanced*. Let’s start with *Basic*.

In the *Basic* (first layer) menu, you can configure:

- **FPS to record at**
- **Recording quality**
- **Audio source to record from**: system audio / microphone / both

Now let’s move on to *Advanced*. Here you can choose:

- **Container type** (file type / extension)
- **Recording mode** - **CFR** or **VFR** (see note below)
- **Whether to flash the screen when recording starts or stops** (see note below)
- **In-Game FPS to record at** (see note below)

> [!TIP]
> **It is almost impossible to break it**
> The script behind this feature has several fallback mechanisms that allow you to record video no matter what. 
> If, for example, you messed up the codec settings, or the file format does not support a certain codec, 
> recording will start in fallback mode, where your CPU will be used as the encoder. 
> After you finish recording, Vibranium will tell you that something went wrong, but the recording was saved anyway. 

> [!NOTE]
> **What are CFR and VFR?**
>
> - **CFR (Constant Frame Rate)**: Records at a steady rate (e.g., a solid 60 FPS). Best for editing and highly compatible.  
> - **VFR (Variable Frame Rate)**: Adjusts the frame rate dynamically to match performance. More efficient for direct recording but can cause sync issues in some editors.

> [!NOTE]
> **Flash Effect**
>
> One of Vibranium’s visual touches is the flash effect. It briefly flashes the screen when a fullscreen screenshot is taken or when video recording starts or stops.  
> This works at the color management level (a Wayland feature), so you won’t see those flashes in the recorded video or screenshot.  
> This option is unavailable when animations are disabled.

> [!NOTE]
> **In-Game FPS**
>
> Vibranium has a built-in window rule with a fairly broad regex pattern that detects as many game windows (titles/classes) as possible, applying the `game` tag to them.  
> When this option is enabled and you start recording while a tagged game window is active, 
> Vibranium automatically switches to a higher recording FPS (default is 60).
>
> For example, if your default recording FPS is 30 and *Higher In-Game FPS* is enabled and set to 120, then:  
> - Regular recordings will capture at 30 FPS.  
> - Recordings started while playing a detected game (e.g., CS2) will capture at 120 FPS, reverting to normal after that session if the active window isn’t a game.

## Night Light

> ***Vibranium Menu > Vibranium Settings > Configure Vibranium > Night Light***

> [!TIP]
> When active, you can adjust temperature by scrolling on the Waybar icon

*Night Light* configuration is simple and bare-minimum. You can toggle tne night light itself and set the temperature.
Temperature changes applied instantly.

## Color Picker

> ***Vibranium Menu > Vibranium Settings > Configure Vibranium > Color Picker***

> [!TIP]
> You can pick a color from the screen by pressing `CTRL + ALT + C`

In this section, you can configure some settings for the *Color Picker*:

- **Whether to show live preview** (see note below)
- **Whether to reduce sensitivity when picking colors** (see note below)
- **Whether to show the selected color in notifications** (see note below)

> [!NOTE]
> **Live preview**
>
> If true, the HEX color of the pixel under the cursor will be displayed when *Color Picker* is launched

> [!NOTE]
> **Sensitivity**
>
> If true, the cursor sensitivity will be reduced when Color Picker is launched.
> This can be useful when you have high default sensitivity or a HiDPI monitor and need to select a specific pixel precisely.

> [!NOTE]
> **Live preview**
>
> If true, a small square in the color of the selected pixel will be drawn in the body of the notification. 
> Depends on imagemagick, which is installed by default.


