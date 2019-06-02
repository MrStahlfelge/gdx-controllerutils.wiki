The `AdvancedController` interface gives you access to controller features that are not accessible by libGDX' core `Controller` interface. This way, you can get game controllers to vibrate on desktop, but there are more features available.

Add the dependency to the core project:

        compile "de.golfgl.gdxcontrollerutils:gdx-controllers-advanced:$cuversion:sources"

And of course, you need to add the sources to your HTML project:

        compile "de.golfgl.gdxcontrollerutils:gdx-controllers-advanced:$cuversion:sources"

After doing so, you check if a `Controller` is an instance of `AdvancedController` from your game to access the new features.