# Welcome to the PCGL wiki!
PixelCraft Game Library is a library to make games easier, currently only available for jMonkeyEngine, this is it's official wiki.

### A list of subjects to cover:
* [Using the main `PixelApplication` class](https://github.com/EpicestGamer/PixelcraftGameLib/wiki#using-the-main-pixelapplication-class)
* [Creating a launcher](https://github.com/EpicestGamer/PixelcraftGameLib/wiki/Creating-a-Launcher)
* [Loading a map](https://github.com/EpicestGamer/PixelcraftGameLib/wiki/Loading-a-map)
* Creating interactable items
* Creating dialogues
* Using scripting

##Using the main `PixelApplication` class
All you have to do to use the `PixelApplication` class is to  extend off of `PixelApplication` instead of `SimpleApplication`, this gives you access to a couple things, such as

* Loading without interrupting the render loop
* Initialization of physics when loading
* Initialization of filters when loading
* Initialization of scripting when loading
* Options to put things
* A static `currentApplication` variable for use in scripting