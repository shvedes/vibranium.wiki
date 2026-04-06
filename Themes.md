# Vibranium Themes

Vibranium offers two types of themes: theme families and standalone themes. Theme families include multiple variations and are likely familiar to you. They include:

- [**Tokyonight**](https://github.com/folke/tokyonight.nvim)
- [**Everforest**](https://everforest.vercel.app/)
- [**Catppuccin**](https://catppuccin.com/)
- [**Nightfox**](https://github.com/edeneast/nightfox.nvim)
- [**Rosé Pine**](https://rosepinetheme.com/)
- [**Gruvbox**](https://github.com/morhetz/gruvbox)
- [**Osaka**](https://github.com/craftzdog/solarized-osaka.nvim) (includes the Osaka Jade variant ported from Omarchy)

The **Standalone** category includes themes that do not belong to a specific family, such as [**Evergarden**](https://github.com/everviolet/nvim), [**Deep Forest**](https://github.com/abhijeet-swami/omarchy-forest-green-theme), [**Dracula**](https://draculatheme.com/), and others.

## Omarchy Themes

Yes, Vibranium supports themes designed for Omarchy - but it’s not quite that simple.

Although Vibranium is an Omarchy-like project, it is not a fork and was written from scratch.
Vibranium supports themes for Omarchy 3.3.0 and later. More specifically, it supports themes that include the `colors.toml` file defining the base colors.

> To install an Omarchy theme, go to ***Vibranium Menu > Install > Theme***.

Before installation, the installer checks for the presence of `colors.toml` without downloading the full theme. If the file is missing, the installation is canceled.

## Templates

As mentioned above, Vibranium uses template files to automatically generate configurations from `colors.toml`.

Two types of templates are supported:
- Standard Omarchy-like `colors.toml` (mostly base16 colors)
- `colors-extended.toml`, which supports a wider range of colors and shades

The extended format allows you to create higher-quality themes using a single file.

The template parser used to generate application configs has been adapted for Vibranium and includes several quality-of-life improvements.
In addition to basic syntax, placeholders can automatically adjust color parameters, convert to RGB, apply HEX opacity, and more.
Learn more about the syntax [here](https://github.com/shvedes/vibranium/blob/master/bin/vb-theme-set-templates).

### What Apps Are Affected?

Almost everything that integrates with Vibranium, and even a bit more.
This includes terminal colors, WM, Waybar, menus, dunst, and more.

Qt and GTK themes are also fully generated to match the current theme. Yes, dynamic Qt and GTK theming.

In addition to core components, themes are generated for third-party applications such as Obsidian\*.

If a theme does not provide its own Neovim colorscheme, Vibranium generates one using templates.
This is not ideal, especially with a basic `colors.toml`, but still better than the default Neovim theme.

Other applications with dynamically generated themes:

- **Zathura**
- **Obsidian**

Planned applications:

- **Discord**\*\* (or Vesktop)
- **Spotify** (Spicetify theme)

> \* To apply the Vibranium theme in Obsidian, you must first have an existing vault.
> Go to Obsidian Settings > Appearance and select the *Vibranium* theme from the dropdown menu.
> If the theme is not listed, try switching to another theme and then back again.
> This may indicate that the theme has not yet been generated from the template (for example, if the vault was just created).

> \*\* The current Omarchy implementation only supports base16 for Discord, which is too limited. Full support will require a custom theme implementation based on extended templates.

### How To Create a Theme

Thanks to `colors-extended.toml`, you can create a high-quality theme using just a single file.
All appearance-related settings are defined in one place.

To create a custom theme, make a folder with the theme’s name in `~/.config/vibranium/themes`.

This folder must contain a `theme.info` file describing the basic metadata. Example:

```bash
# Human-readable family name
# Leave empty if the theme is standalone
FAMILY=MyFamily

# Human-readable theme variant
VARIANT=MyVariant

# Whether the theme is light
LIGHT=false
````

In addition to `theme.info`, the folder must include either `colors.toml` (see Omarchy examples) or, preferably, `colors-extended.toml`, which defines all theme colors.

The `colors-extended.toml` example:
[https://github.com/shvedes/vibranium/blob/master/themes/nightfox-nightfox/colors-extended.toml](https://github.com/shvedes/vibranium/blob/master/themes/nightfox-nightfox/colors-extended.toml)

The folder should also contain a `backgrounds/` subdirectory with at least one background image.

This is the minimum required for the theme to work across the Vibranium ecosystem.
For more precise control, you can provide configuration files for specific applications. If present, these will take priority over generated templates.

A complete example of a fully featured theme can be found here:
[https://github.com/shvedes/vibranium/tree/master/themes/nightfox-nightfox](https://github.com/shvedes/vibranium/tree/master/themes/nightfox-nightfox)

Themes generated entirely from `colors-extended.toml`:

* [Biscuit](https://github.com/shvedes/vibranium/tree/master/themes/biscuit)
* [Ristretto](https://github.com/shvedes/vibranium/tree/master/themes/ristretto) (Omarchy port)
* [Deep Forest](https://github.com/shvedes/vibranium/tree/master/themes/deep-forest)

> After creating a theme, you can apply it from the Themes menu (Ctrl + Alt + T).

## Screenshots

See [THEMES.md](https://github.com/shvedes/vibranium/blob/master/.github/THEMES.md).

> [!NOTE]
> These screenshots are outdated. Vibranium now includes many more themes.
