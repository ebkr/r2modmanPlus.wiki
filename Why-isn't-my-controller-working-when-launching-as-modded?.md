# Overview

If the game opens a terminal window when launched as modded, there's a high chance that terminal window is consuming the controller input and the game never receives them.

In order to get the controller working again, you should look for a way to disable the terminal window. The methods for doing so vary depending on the mod loader used, here are instructions for the known ones:

## BepInEx

In games where BepInEx is used as the mod loader, the terminal window can be disabled by editing the BepInEx core config as shown below:

![image](https://user-images.githubusercontent.com/8225825/207113150-908a2c9a-375f-4341-8c39-8e045dee54af.png)
![image](https://user-images.githubusercontent.com/8225825/207113167-9e3ea70d-5645-45a6-8bc0-acc44b0a951c.png)

> **Note**
> Remember to save the settings!

> **Note**
> If you have no configs, make sure to launch the game as modded at least once after installing BepInEx. Configs are generated on launch.