
If you have been using WM for a long time, you probably already have your own set of shortcuts that you are used to,
and that's okay. In this case, your shortcuts will most likely differ from the default Vibranium shortcuts, 
and you will find them inconvenient at first. You can, of course, change them, but before you do, 
I want to explain the philosophy behind the default keybindings.

# The Keyboard Shortcuts

Let's take a look at the diagram, which shows examples of several shortcuts.

![](./assets/layout.png)

Where:

- **Blue** - the main modifier, AKA **SUPER** or **Windows** key
- **Green** - auxiliary key for main modifier
- **Orange** - a combination CTRL + ALT for actions

Vibranium strives to minimize mouse usage as much as possible, which is why, for example, it does not have an icon in the Waybar that launches the launcher. 

For basic window management, we chose an option similar to vim navigation, but slightly different from it. To make it easier to understand, imagine that we moved `W`, `A`, `S`, `D` to the right side of the keyboard and renamed them `I`, `J`, `K`, `L`. 

The key combinations in Vibranium are designed to minimize right palm travel for non-standard actions. For example, to open the Utilities menu, you simply hold down `CTRL` and `ALT` (orange) with your left palm and then press U with your right palm (which intuitively means Utilities). Your left palm hardly moves, acting as a modifier in this case. 

Alternatively, you can visualize the areas designated for each palm:

![](./assets/split_layout.png)
<sup><sup>yes, now it's ISO layout, sorry</sup></sup>

Where the left palm is responsible for the entire left side, and the right palm is responsible for the right side.

## They Are Intuitive

**You won't find any bullshit shortcuts here that serve no apparent purpose**. 
There won't be any crap like `SUPER` `CTRL` `SHIFT` `SPACE` to open some menu.
Each shortcut has one goal: to ***be intuitive***. 

For example, to open the menu of available themes, you press `CTRL` `ALT` `T` \
To open the *Utilities* menu, you press `CTRL` `ALT` `U` \
To change the current background, press `CTRL` `ALT` `W` \
Password manager? `CTRL` `ALT` `P` \
Toggle fullscreen window? `SUPER` `F` \
Open clipboard? `SUPER` `V` \
Clear clipboard? `SUPER` `SHIFT` `V` \
Mute microphone? `SUPER` `M` (hardware keys also work)

Each key intuitively represents the action it performs.

As you may have noticed, some shortcuts are taken from other environments/operating systems. 
For example, to take a screenshot of the selected area, you use the familiar `SUPER` `SHIFT` `S`, 
which is the default in *KDE*, *GNOME*, and *Windows*; to open the power menu, use `CTRL` `ALT` `DELETE`

### Summary

The `SUPER` and `SUPER` `SHIFT` modifiers are used for basic actions. This includes:

- Window placement
- Window management
- Workspace management
- App launcher
- Screenshots
- Some media functions (microphone mute)
- GUI file manager

For “other” additional actions, the `CTRL` `ALT` modifiers are used. These include:

- Opening the menu
- Screen recording
- Changing the background
- Other actions (e.g. `CTRL` `ALT` `F`)

You can find a list of all available combinations by going to ***Vibranium Menu** > **Help** > **Keyboard Shortcuts***
