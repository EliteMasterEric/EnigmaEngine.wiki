# Building

Building Enigma Engine is easy, as long as you follow the guide carefully. If you miss a step, and an error pops up, it's your fault and not mine.

Note that this guide is for developers who want to contribute changes to the Enigma Engine itself.

* If you just want to play the game, go to [the releases tab](https://github.com/MasterEric/Enigma-Engine/releases) instead.
* If you want to make a basic mod, go to the [ModCore tutorial](https://github.com/MasterEric/Engima-Engine/wiki/modding-guide).

## Prerequisites

* A machine with the platform you want to build for. You can't make a Windows build on a Mac, you can't make a Linux build on Windows, etc.
    * If you're making a build for HTML5/browser, you can use any platform.
* Familiarity with the command line for your operating sytem (Powershell or CMD on Windows, the terminal on Mac/Linux).
* [Visual Studio Code](https://code.visualstudio.com/), the preferred development environment for Enigma Engine. The repo includes several launch configurations and settings for VS Code that make development easier.

## Pro Tip

Make sure you go into your Windows Defender settings and [make an exclusion for any development folders](https://support.microsoft.com/en-us/windows/add-an-exclusion-to-windows-security-811816c0-4dfd-af4a-47e4-c301afe13b26). Otherwise, Windows will scan all your binaries as you generate them, causing a massive performance hit.

## Dependencies

You will need to install the following dependencies:

* [Haxe (Latest Version)](https://haxe.org/download/). If you're already using 4.1.5, that should work fine, but I haven't had any issues with 4.2.3 and it's easier to download and use the latest version.
* Git
    * On Windows and MacOS platforms, you can download this from [git-scm](https://git-scm.com/downloads).
    * On Linux platforms, use the package manager for your distro. If you're on Ubuntu, run `sudo apt install git`. If you're not on Ubuntu, you already know how to install Git.

### Windows Visual Studio Dependencies

This one is a pain. If you're on Windows, building for it requires installing several gigabytes of SDKs.

Go to [this link](https://visualstudio.microsoft.com/downloads/) and download Visual Studio 2019 edition, then when prompted with downloading additional components, choose these:

-   MSVC v142 - VS 2019 C++ x64/x86 build tools
-   Windows SDK (10.0.17763.0)

## Haxe Library Dependencies

Now that all the other dependencies are done, we will need to install the Haxe libraries we need. Thankfully, this is easy, since it can be done through haxelib.

Open the command line for your OS and run these to install the libraries used for the game engine:
```
haxelib install lime
haxelib install openfl
haxelib install flixel
haxelib install flixel-tools
haxelib install flixel-addons
haxelib install flixel-ui
```

Then run this to set up console commands you will be using:
```
haxelib run lime setup
```

Then run this to install the dependencies that Enigma Engine uses:
```
haxelib install tjson
haxelib install haxe-strings
haxelib install firetongue
haxelib install hxcpp-debug-server
haxelib install hscript
haxelib install actuate
haxelib remove faxe
haxelib git faxe https://github.com/EnigmaEngine/faxe
haxelib remove polymod
haxelib git polymod https://github.com/EnigmaEngine/polymod
haxelib git discord_rpc https://github.com/Aidan63/linc_discord-rpc
haxelib remove linc_luajit
haxelib git linc_luajit https://github.com/EnigmaEngine/linc_luajit
haxelib git hxvm-luajit https://github.com/nebulazorua/hxvm-luajit
haxelib git discord_rpc https://github.com/Aidan63/linc_discord-rpc
```

Then run these to install extension-webm, which is used for cutscenes:
```
haxelib remove extension-webm
haxelib git extension-webm https://github.com/EnigmaEngine/extension-webm
lime rebuild extension-webm <PLATFORM>
```
Remember to replace `<PLATFORM>` with either `windows`, `mac`, or `linux` depending on what you use.

## Downloading the Game

We're going to use Git to clone the repository.

PRO TIP: If you're looking to become an experienced programmer, you need to learn to use Git and use it well. Do some research and find some good tutorials that explain how a Git repository is structured and how to properly interact with one.

If you're just looking to build the game, perform the following steps:

* Open the command line and use `cd` to navigate to the directory where you want to put the game.
* Run the following command:
```
git clone https://github.com/MasterEric/Enigma-Engine
```
* The uncompiled game files will now be in the directory you set.
* (OPTIONAL) If you want to use a specific version of Engima Engine, run `cd` to enter the folder, then run `git checkout 0.1-EE` or whatever version you want to download.

## Compiling the Game
There are two ways to build and run the game during development:

You can simply run `lime build windows`, but this is a bit clunky and it also misses out on a bunch of useful tools.

The recommended method is the following:

* Open Visual Studio Code and open the repository folder.
* When the workspace opens, you will be presented with a popup telling you to install some recommended extensions. Do this (you'll only have to do this once).
    * This will add support for Haxe syntax highlighting, Haxe code style formatting, support for the Lime build tool, and support for the HXCPP debugger.
* Click the arrow in the left side to switch to the Run and Debug tab.
* Select the platform you want from the dropdown and click the Run button.

This will automatically rebuild the game for you, then run the game, with debugging features enabled. Check out the page on [Development](/EnigmaEngine/EnigmaEngine/wiki/development) for more information on the game's development tools.