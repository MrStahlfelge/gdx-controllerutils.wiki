## Installation
Add the dependency to your core project: 

    compile "de.golfgl.gdxcontrollerutils:gdx-controllerutils-scene2d:$cuversion"

For GWT, of course the source is needed in the HTML project:

    compile "de.golfgl.gdxcontrollerutils:gdx-controllerutils-scene2d:$cuversion:sources"

and the inheritance in gwt.xml:

    <inherits name="de.golfgl.gdx.controllers.controller_scene2d" />

## Usage

Despite its name, you can use `ControllerMenuStage` and the other classes even without game controllers, but to make your game's GUI fully keyboard operable.

### ControllerMenuStage
Use `ControllerMenuStage` instead of `Stage` in your game. Every Actor that should be operable by buttons must be posted to the Stage by calling `addFocussableActor`:

        stage.addActor(playButton);
        stage.addFocussableActor(playButton);

The initially focused Actor must be set by calling

        stage.setFocussedActor(playButton);

That's all. If the focussed actor is not highlighted according to the skin's mouse over style, make sure that the actor is layed out correct before calling `setFocussedActor`, typically by calling `validate()` on a surrounding Table.

#### More options
You can also set an actor that is automatically hit when Escape (or back on Android) is pressed:

        stage.setEscapeActor(exitButton);

You can override most methods in `ControllerMenuStage` to adjust its behaviour to your needs. Interesting methods for this are `isXxxKeycode` and `onFocusLost`/`onFocusGained`.

### ControllerMenuDialog
`ControllerMenuDialog` is a dialog adjusted to use with `ControllerMenuStage`: it automatically focuses its first button when shown, and restores the focus to the last Actor of the parent stage when hidden.

When you add own buttons to the dialog without calling the `button()` methods, make sure to add it to `buttonsToAdd` array. All Actors listed in this array will be posted as focusable Actors to the Stage when ControllerMenuDialog is shown.

### ControllerScrollablePane
`ControllerScrollablePane` is a ScrollPane that you can use if you want that your ScrollPane can scroll on arrow keys or d-pad buttons.