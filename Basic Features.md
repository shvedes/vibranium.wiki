
Vibranium's goal is to provide a simple way to configure your desktop via rofi menus and minimize manual config editing.
However, for some advanced tasks like monitor configuration, custom keyborad shortcuts, window rules, etc you'll still
have to edit configs manually.

# The Basics

Lets start with the basics functions. This includes *night light* configuration, *idle timeouts*, *audio (volume)* settings,
*screenshot* options, builtin *screen recording* settings, *brightness* settings, and even the color picker configuration
(although it isn't fully ready yet).
All options mentioned below are available in ***Vibranium Menu > Settings***

## Idle Timeouts

> ***Vibranium Menu > Settings > Idle***

You can configure how long it takes to lock your session and go to sleep.
The first option represents idle time until session lock.
The second option represents idle time until system sleep (suspend).

## Audio

> ***Vibranium Menu > Settings > Audio***

Sound settings are fairly simple, but Vibranium still gives you a few nice touches to play with.
Here you can configure:

- **Volume change feedback** - show visual feedback when changing system volume.
- **Notification type** - choose between a plain notification (default) or [OSD](https://en.wikipedia.org/wiki/On-screen_display) overlay.
- **Maximum volume limit** - extend the maximum volume beyond 100%, up to 150%.
    - Technically, there’s no hard limit, but for the sake of your ears, 150% is the sensible maximum.
- **Audio feedback sounds** - enable short sound effects (similar to GNOME or KDE’s beeps and boops) when changing volume.
    - You can pick whichever sound effect you prefer.
- **Volume change step** - defines how much the volume changes per adjustment.
    - The default step is 5%, but you can set any value you like.
- **Hear my voice** - self-explanatory, I guess.

## Waybar Configuration

> ***Vibranium Menu > Settings > Waybar***

Here you can configure the default Waybar appearance.
Adjust the bar’s position, height, module margins, and more.
You can also toggle any module included with Vibranium and configure individual modules to your preference.

While Vibranium allows you to customize its configuration, be aware that heavily modifying the Waybar config may cause some module settings to disappear from the Vibranium settings menu. This behavior is intentional to prevent configuration breakage.

## Brightness

> ***Vibranium Menu > Settings > Brightness***

> [!TIP] If your only monitor is external one (e.g. via HDMI/DP) and your keyboard doesn't have brightness keys, you can change the brightness by pressing `SUPER + SHIFT + F10/F11`

You can even customize the brightness adjustment settings a little. In this section, you can choose:

- **Whether to use the DDC protocol** to adjust brightness on external monitors
- **Whether to use OSD feedback**
- **Brightness change step**

## Recording

> ***Vibranium Menu > Settings > Recording***

> [!TIP]
> You can start recording by activating the corresponding menu via `CTRL + ALT + R`

That’s my pride and joy right there. Vibranium includes a simple built-in screen recorder - specifically, `gpu-screen-recorder`.
Recording settings are split into two menus: *Basic* and *Advanced*. Let’s start with *Basic*.

In the *Basic* (first layer) menu, you can configure:

- **FPS to record at**
- **Recording quality**
- **Audio source to record from**: system audio / microphone / both

In *Advanced*, you will find:

- **Container type** (file type / extension)
- **Recording mode** - **CFR** or **VFR** (see note below)
- **Whether to flash the screen when recording starts or stops** (see note below)

> [!TIP]
> **Almost impossible to break**
> The script behind this feature includes several fallback mechanisms that let you record video under any circumstances.
> For example, if the codec settings are incorrect or the chosen file format doesn’t support a specific codec, recording will automatically switch to fallback mode, using your CPU as the encoder.
> Once the recording is finished, Vibranium may alert you that something went wrong—but rest assured, the recording will still be saved.

> [!NOTE]
> **What are CFR and VFR?**
>
> - **CFR (Constant Frame Rate)**: Records at a steady rate (e.g., a solid 60 FPS). Best for editing and highly compatible.
> - **VFR (Variable Frame Rate)**: Adjusts the frame rate dynamically to match performance. More efficient for direct recording but can cause sync issues in some editors.

> [!NOTE]
> **Flash Effect**
>
> One of Vibranium’s visual touches is the flash effect. The screen briefly flashes when a fullscreen screenshot is taken or when video recording starts or stops.
> This operates at the color management level (a Wayland feature), so the flashes will not appear in the recorded video or screenshots.
> This option is unavailable when animations are disabled.

## Night Light

> ***Vibranium Menu > Settings > Night Light***

> [!TIP]
> When active, you can adjust the temperature by scrolling on the Waybar icon.

*Night Light* configuration is straightforward and minimal. You can toggle Night Light on or off and set the temperature.
Temperature changes are applied instantly.

## Screenshots

> ***Vibranium Menu > Settings > Screenshots***

You can fine-tune how your screenshots are captured.
Choose the file type, adjust JPEG compression, decide where screenshots are saved, and more.

## Color Picker

> ***Vibranium Menu > Settings > Color Picker***

> [!TIP]
> You can pick a color from the screen by pressing `CTRL + ALT + C`

In this section, you can configure some settings for the *Color Picker*:

- **Whether to show live preview** (see note below)
- **Whether to show the selected color in notifications** (see note below)

> [!NOTE]
> **Live preview**
>
> If enabled, the HEX color of the pixel under the cursor will be displayed when *Color Picker* is launched.

> [!NOTE]
> **Live preview**
>
> If enabled, a small square showing the color of the selected pixel will be displayed within the notification.
> This feature depends on ImageMagick, which is installed by default.
