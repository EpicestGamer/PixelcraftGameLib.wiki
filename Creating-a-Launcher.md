# How to make a Launcher

To start out you should make a main file, this will run your game. We will create a `AppSettings` object loading from a identifier for your game,

So now we have something like this*:
```
 public static void main(String[] args) {
  AppSettings settings = new AppSettings(true);
  try {
   settings.load("MyGameIdentifier");
  catch (BackingStoreException e) {
   //TODO: code to alert something that this happened, for now, it does not need to do anything
  }
 }
```
*note, this is not a entire class, just the function to run your program

Now we make a `SimpleApplication` object that represents your game, and to make sure the settings always displays your game name correctly, we use `AppSettings.setTitle()` to set it to your game's name, and then create a `Launcher` object and put our SimpleApplication, AppSettings, and identifier as arguments.
```
SimpleApplication app = new MyGame();
settings.setTitle("My Game: The Game");
Launcher launcher = new Launcher(app, settings, "MyGameIdentifier");
```
We then set it visible to show the user the launcher.
```
 public static void main(String[] args) {
  AppSettings settings = new AppSettings();
  try {
   settings.load("MyGameIdentifier");
  catch (BackingStoreException e) {
   //TODO: code to alert something that this happened, for now, it does not need to do anything
  }
  SimpleApplication app = new MyGame();
  settings.setTitle("My Game: The Game");
  Launcher launcher = new Launcher(app, settings, "MyGameIdentifier");
  launcher.setVisible(true);
 }
```

If we want to go further we can add a game about tab to the about tab in the Launcher.
```
JPanel aboutPanel = new AboutPanel();
launcher.addAboutPanel(aboutPanel);
```

Or add a splash image to our launcher using a non-static object (which happens to be the about panel)
```
launcher.setLauncherImage(aboutPanel.getClass().getResource("Splash.png"));
```