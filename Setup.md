## Overview

1. Install Minecraft Java
2. Setup fabric loader
3. Use the mod manager to install the mods

## Setting up fabric loader

1. Install Minecraft Java from the launcher and run it atleast once.
2. [Download](https://fabricmc.net/use/installer/) the fabric installer.
3. To run it you must have java installed on your pc as well, use [this](https://www.oracle.com/java/technologies/downloads/) (install jdk 18)
4. After that, you can run the fabric installer and install fabric loader for your Minecraft.
5. Now reopen the Minecraft launcher and now you should see `fabric loader` in the installed versions list which should be right before the `play` button, select it if not selected.

*Note that in addition to the loader, you will also need the fabric api mod to run mods.*

## Installing mods with the Mod Manager

1. [Download](https://github.com/accessible-minecraft/mod-manager/releases/latest/download/Mod.Manager.zip) the mod manager.
2. Extract it anywhere you want, the Downloads folder should be fine.
3. To run the launcher use the `run-on-windows.bat` or `run-on-unix` file according to your os type. (It also requires java to be installed)
4. After opening the manager, navigate to the `Profiles` panel and select the `Edit Current Profile` button, this will open up dialogues asking you the location of the `minecraft` folder and the Minecraft version that you want the mods for. 
    - Make sure to select the version that selected while installing fabric loader, by default it should be `1.19` for both the manager and the fabric loader.
    - The folder location should be the same for everyone if you haven't changed the default settings in the launcher and should be detected by the manager but you can verify it by using the `Open Directory` and see if it opens the correct folder.
5. Navigate to the `Mods` panel and install the mods. You can also install nvda controller dll from the `Install Nvda Dll` button.

### Mod Manager mods list

**Necessary:-**

- Fabric API (Required to run the mods)
- Accessibility Plus Extended
- Easy Life
- Numpad Camera Controls
- Controls Menu Bug Fix

**Other:-**

- Presence Footsteps
- Sound Physics
- Atmosfera
- Mod Menu