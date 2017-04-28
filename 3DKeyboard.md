# 3DKeyboard
3DKeyboard is a blueprint Actor class that contains the KeyboardWidget so that it can be displayed in a 3D space. Window Focusable is turned off to prevent presses on the keyboard taking the focus away from the WidgetInteraction (the textbox).

## Event Graph
* Sets the Widget Interaction KeyboardWidget to 3DKeyboard's Widget Interaction.
* Binds the EnterPressed event of the keyboard, which sets the visibility of the keyboard to hidden and turns off collisions so the player can't press a key while it is invisible.