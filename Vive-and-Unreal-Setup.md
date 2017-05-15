# Vive and Unreal Setup
## Vive Setup
### Basic Steps
1. Put the two lighthouses on tripods facing each other.
2. Plug the headset into the orange end of the box and plug the other end into the computer. 
3. Launch SteamVR on the computer.
4. In the popup box, click on the SteamVR dropdown and Run Room Setup. Room Scale is for walking around, Standing Room Only is for staying in one spot.

Now you should be able to use the SteamVR menu on the Vive.

### Notes
* You can quickly recalibrate the room by going to SteamVR->Settings->Developer->Quick Calibrate.

* To hear the audio in both the headphones and the speakers:
1. The computer sound output should be set to Speakers: High Definition Audio Device
2. In SteamVR->Settings->Audio, set Mirror audio to device: Speakers: High Definition Audio Device. Everything else in Audio should be set to Do not change device.

* We have found that shiny surfaces interfere with the Vive tracking. The sync cable will help a bit with this, but if this is being set up in the CS Lounge (aka Inner Sanctum), make sure both lighthouse tripods are in the carpeted area.

### Troubleshooting
Follow these steps in order to troubleshoot the lighthouses not connecting or the headset not turning on. Make sure it is still not working before moving on to the next step.
1. If the lighthouses are not connecting (turning green), make sure they are on channels B and C by looking at the letter in the bottom left corner of the lighthouse. If not, press the button on the back of the lighthouse to change the channel. If that doesn't work, go to #3.
2. If the headset is not turning on, reboot the headset by Going to SteamVR->Settings->Developer->Reboot Vive headset.
3. Restart SteamVR. Go to SteamVR->Quit. Then relaunch SteamVR.
4. If you are still having problems, quit SteamVR and Steam. To exit Steam, right click on the icon on the taskbar and click Exit. Then relaunch SteamVR.
5. If the lighthouses still are not connecting, connect them manually by running the long sync cable between them.
6. If all else fails, reboot the computer.
7. If it's still not working, Google it.

If SteamVR won't launch, and you've rebooted the computer, try these steps taken from https://steamcommunity.com/app/250820/discussions/0/365163686064267713/.


1. Delete everyting from C:\Program Files (x86)\Steam **EXCEPT** Steam.exe and folders "steamapps" and "userdata"
2. Open steam.exe (this will trigger a force-update which downloads all necessary files and repairs everything)


## Unreal Setup
### Open Unreal
1. Launch the Epic Games Launcher
2. Click on Launch Unreal Engine

From this point, you can either open Jedi Trainer or start a new VR project.

### Start a new VR Project
This is constantly changing and these docs will likely be obsolete by the time you are reading this. Check the [Unreal Docs](https://docs.unrealengine.com/latest/INT/) for the most updated information. There is a brand new Virtual Reality option available for new projects, and you may want to look into that. As of May 2017, this tutorial uses a Mobile project:
https://docs.unrealengine.com/latest/INT/Platforms/SteamVR/QuickStart/2/index.html

This document works well with the following exceptions: 
1. The MotionController components need to be children of the Scene component.
2. If the static meshes don't show up in VR, try setting their collision to "No Collision."

### Troubleshooting
1. Make sure the game is launched with VR Preview.
2. If controllers are not showing up, you may need to relaunch Unreal. If you are in Jedi Trainer, try the other controller as well.
3. Make sure SteamVR is up and running before you launch Unreal.

These are the only non-programming related issues we ran into. If something else is wrong, it is probably a bug in the code.
