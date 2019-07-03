The `AdvancedController` interface gives you access to controller features that are not accessible by libGDX' core `Controller` interface - if the platform-dependant controller implementation you are using implements this interface. This way, you can get game controllers to vibrate on desktop, but there are more features available. 

### Installation

Add the dependency to the core project:

        compile "de.golfgl.gdxcontrollerutils:gdx-controllers-advanced:$cuversion:sources"

And of course, you need to add the sources to your HTML project:

        compile "de.golfgl.gdxcontrollerutils:gdx-controllers-advanced:$cuversion:sources"

After doing so, you check if a `Controller` is an instance of `AdvancedController` from your game to access the new features.

### Features
The following features are available through the advanced interface. See the [JavaDocs](https://github.com/MrStahlfelge/gdx-controllerutils/blob/master/core-advcontrollers/src/com/badlogic/gdx/controllers/AdvancedController.java) for further documentation.

Check if the returned controller is implementing the intefacew before using it:

```java
if (Controllers.getControllers().get(0) instancoOf AdvancedController {
    // you are safe to use the new methods here
}
```

#### Query available features

    int getMinButtonIndex();
    int getMaxButtonIndex();
    int getAxisCount();
    int getPovCount();
    boolean canVibrate();

#### Vibration

    boolean isVibrating();
    void startVibration(float strength);
    void stopVibration();

#### Connection state

    String getUniqueId();

If more than one controller of the same type is connected, this unique ID helps you identifying a certain controller.

    boolean isConnected();

If you hold references to a controller in your game, you might want to know if this controller is already disconnected without having to look it up in the controllers array.

#### Player Index

Some MFI controllers can show the player index (like the Wii Remotes).

    boolean supportsPlayerIndex();
    int getPlayerIndex();
    void setPlayerIndex(int index);
