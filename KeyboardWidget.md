# KeyboardWidget
KeyboardWidget is a virtual keyboard created in UMG.

## Designer Tab
The keyboard is just a bunch of buttons in Horizontal Boxes.

## Graph Tab
Each button has an OnPressed event which sends a specified character to the WidgetInteraction component, which is the text box in [EndGameMenuWidget](https://github.com/Jedi-Trainer/UnrealProject/wiki/EndGameMenuWidget).

### OnPressed(ENT)
When the DONE button is pressed, this calls the EnterPressed dispatcher, which will make the keyboard invisible. This is bound in [3DKeyboard](https://github.com/Jedi-Trainer/UnrealProject/wiki/3DKeyboard).

### OnPressed(DEL)
Ideally, this would call the Press and Release Key node on Backspace. However, Unreal currently has a bug which prevents this from working. We got around this by calling two Press and Release Key nodes, the first on the left arrow, and the second on Delete, which imitates backspace. The only case where this doesn't work is when a player selects one or more characters and tries to delete them all at once. In this case, it will only delete the left-most one, because it moves the cursor to the far left and calls delete. This needs to be changed as soon as Unreal is fixed.