Some notes on building for Android devices:

* [LuckyDog7](https://github.com/luckydog7/Funkin-android) has a working build of the vanilla game.
* Make sure to have a recent version of Haxe.
* Make sure to download and setup the SPECIFIC VERSION (15c) of the Android NDK specified, and to run `lime setup android` and `lime rebuild extension-webm android`.
* There is a bug breaking Android builds in HaxeFlixel 4.10.0, so you need to install the git version to continue.

When debugging:

* Open the AVD and use he command `lime trace android` to output debug logging from haxe.