## Installation
Add the dependency to your core project: 

    compile "de.golfgl.gdxcontrollerutils:gdx-controllerutils-scene2d:$cuversion"

## Usage

Despite its name, you can use `ControllerMenuStage` and the other classes even without game controllers, but to make your game's GUI fully keyboard operatable.

### ControllerMenuStage
Use `ControllerMenuStage` instead of `Stage` in your game. Every Actor that should be operatable by buttons must be added by calling `addFocussableActor` when adding it to the stage:

        startMenu.addActor(playButton);
        stage.addFocussableActor(playButton);

The first focused Actor must be set by calling

        stage.setFocussedActor(playButton);

That's all.

You can also set an actor that is automatically hit when Escape (or back on Android) is pressed:

        stage.setEscapeActor(exitButton);

You can override most methods in `ControllerMenuStage` to adjust its behaviour to your needs. Interesting methods for this are `isXxxKeycode` and `onFocusLost`/`onFocusGained`.

### ControllerMenuDialog
`ControllerMenuDialog` is a dialog adjusted to use with `ControllerMenuStage`: it automatically focuses its first button when shown, and restores the focus to the last Actor of the parent stage when hidden.

When you add own buttons to the dialog without calling the `button()` methods, make sure to add it to `buttonsToAdd` array.