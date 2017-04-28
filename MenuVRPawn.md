# MenuVRPawn
MenuVRPawn is a separate VR Pawn for the [MainMenu](https://github.com/Jedi-Trainer/UnrealProject/wiki/MainMenu-Level) level. It creates a VR player according to [this](https://docs.unrealengine.com/latest/INT/Platforms/SteamVR/QuickStart/2/index.html) tutorial.

***NOTE: If you are following this tutorial to set up Unreal for VR, note the following differences:***
1.  The MotionController components need to be children of the Scene component.
2.  If the static meshes don't show up in VR, try setting thier collision to "No Collision."

MenuVRPawn also sets up a WidgetInteraction with Debug enabled so it can interact with menus.

## Event Graph
The Event Graph ties both the trigger and thumbpad on the Vive controller to the left mouse button, which is the button used to interact with UMG.