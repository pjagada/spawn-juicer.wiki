# Full Setup Instructions (single and multi)

## Set up your instances

1. [Download](https://multimc.org/) and install MultiMC. I recommend keeping your MultiMC folder directly in your C drive to avoid having any spaces in your file path.
2. Click the "Add Instance" button and create an instance in the version you will be playing. Make sure not to put any spaces in the instance name. Something like `1.16.5_1` is a good idea; don't do `1.16.5 1`. I recommend keeping all your instances of one version in a version group.
3. Click on the instance click the "Edit Instance" button to set it up.
4. Install the latest version of fabric
5. [Add your mods](https://www.minecraftspeedrunning.com/public-resources/mods). Atum is required, do not use Krypton
6. Add any Java arguments/select your Java
7. Launch your instance and configure all of your settings. Make sure to turn the global options path on if you are using SpeedrunIGT.
8. Create a world, and press F3+P when you are in that world.
9. Close the game.
10. Configure your sleep background settings and any other config files.
11. If you are going to multi-instance, right click on that instance in MultiMC and click the "Copy Instance" button to copy it. Make sure to select "copy saves" and rename the instance (`1.16.5_2` for example).
12. Repeat the above for how many ever instances you plan on using. Start with more than you think you can handle, since it's easier to remove instances than it is to add them.

## Initial macro setup
1. [Download](https://www.autohotkey.com/) and install AutoHotkey
2. [Download the latest release](https://github.com/pjagada/spawn-juicer/releases/latest) and extract all into one folder.
3. Open up all your instances (for the initial setup, make sure you keep track of the order and which one is which, so open them slowly).
4. Slide your instance icons to the left side of the taskbar in order. Instance 1 should be the left-most instance, Instance 2 should the second from the left, and so on.
5. Run the `1_InstanceSetup` script by double clicking on it. If it doesn't have the icon as shown below, you may need to right click on the file, click "Open with"->"Choose another app"->"More apps"->"Look for another app on this PC", go to `C:\Program Files\AutoHotkey`, and double click on `AutoHotkeyU64.exe`. Check the "Always use this app to open .ahk files" and hit "OK".

![image](https://user-images.githubusercontent.com/62087304/173407005-5444555c-26a7-4be0-afa2-19578c6eb6ef.png)

6. All that script does is place a file called `instanceNumber.txt` with a single digit in that file into your `.minecraft` folder (it does this for all of your instances), so if the script fails, you can just do this manually.

Since your instances have that file, you no longer need to open them up slowly, move them to the front of the taskbar, or remember which one is which.

## Repeated configurations
1. Right click on `2_options` and click "Edit Script" or open the file with your preferred text editor (I find it easier to use something like VSCode rather than just using Notepad).
2. Configure the options