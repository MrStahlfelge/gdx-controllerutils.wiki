To use the MFI controller implementation in your iOS project, add the dependency to your build.gradle file's ios section:

        compile "de.golfgl.gdxcontrollerutils:gdx-controllers-iosrvm:$cuversion"


Change your IOSLauncher to use the initialize the iOS Controller implementation. It is important to initialize it not before your game's create() method is called, because Gdx.app reference might not be set. On the other hand, you must initialize it before your first call to `Controllers.getControllers`. So best place is a overriden create method:

    GdxGame game = new GdxGame() {
        @Override
        public void create() {
            IosControllerManager.initializeIosControllers();
            super.create();
        }
    }
    return new IOSApplication(game, config);
