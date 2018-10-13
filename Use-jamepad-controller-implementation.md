Change the following lines in your build.gradle's desktop project:

        compile "com.badlogicgames.gdx:gdx-controllers-desktop:$gdxVersion"
        compile "com.badlogicgames.gdx:gdx-controllers-platform:$gdxVersion:natives-desktop"

to: 

        compile "de.golfgl.gdxcontrollerutils:gdx-controllers-jamepad:$cuversion"

Note: desktop-jamepad is implemented in controllerutils 0.1.2 and later.