# Requirements
 
Both VS 2015 and 2013 runtimes (x64 editions): [2015](https://www.microsoft.com/en-gb/download/details.aspx?id=48145), [2013](https://www.microsoft.com/en-gb/download/details.aspx?id=40784).

When you first download Mod Tools, one of the many things you should do is download [L3akMod](https://mega.nz/file/cVpmDBZA#9frRl0NLk6hg7PA0tvBm6MItZeRSN_DDyrtht_fghUs).

This .dll file goes into your Root Black Ops 3 directorys bin folder as such: _**```F:\Steam\steamapps\common\Call of Duty Black Ops III\bin```.**_

![image](https://user-images.githubusercontent.com/114828812/193423784-56de35b3-9de5-43cf-8a37-7a8c994021a2.png)

What this .dll allows you to do is to utilise Lua in Black Ops 3 Mod Tools, this means that you can download and use released HUD's and other released stuff like in-game menus in your custom maps/mods. Without this .dll Lua will not be useable in any capacity as the Compiler didn't support Lua on release of the tools.

Thanks to _**```The D3V Team (DTZxPorter, SE2Dev, Nukem)```**_ we today have access to Lua in Black Ops 3 Mod Tools.

## Main HUD Base

The HUD base is your main LUA file.

This is where everything you make for your HUD will be required & placed, think of this file as a ```Container```.

If you're planning on doing any editing to the HUD for your map/mod then please be sure to download [Here](https://mega.nz/file/PqxQTDjY#5KIBaBDsJ3ZOJ9mk8yelYCi3fB0VFXqj8pbQDNlKVbs).

# Applications To Consider
## LUI Editor

LUI Editor is an application made by ```LilRifa```.
What this application does is it makes it easier to get placements for Elements on screen.

LUI Editor is definitely the "better" application to use as it works with not just placing one element on screen but also works with adding widgets inside of other widgets.
You can download LUI Editor from [Here](https://mega.nz/file/zzRCibYR#R4IZQ1OMwKYFH7SkLf4jaCT1bSjintvuc_g826NjAMA).

Thanks To ```LilRifa``` for the application!

## LuiGUI

LuiGUI is an application made by ```Ardivee```.
What this application does is it makes it easier to get placements for Elements on screen just like ```LilRifa's LUI Editor```.

LuiGUI isn't the "best" application to use but it still does what it was intended to do, which was to give you a easier time when placing elements on screen. 
You can download LuiGUI from [Here](https://mega.nz/file/T2gGxbLY#gEPhSpgLOqa_0t6V05akXT3eDw8vcc1b-HMoGLf3axU).

Thanks To ```Ardivee``` for the application!

# How To Require LUA Files
## Requiring In LUA

Inside of your Main HUD that you downloaded earlier you'll see a bunch of ```require``` lines at the top of the file.

These ```require``` lines are for other LUA files that this file uses.
When you create a LUA file that you want to appear on the HUD you will require that file inside of this Base HUD file.

To ```require``` a file you would do:
```
require("ui.uieditor.widgets.hud.YOURLUAFILENAME")
```
From here you would just change ```YOURLUAFILENAME``` to your LUA files name.

Otherwise if your LUA file is in a custom folder inside of the ```hud``` folder then you would do:
```
require("ui.uieditor.widgets.hud.YOURFOLDERNAME.YOURLUAFILENAME")
```
From here you would just change ```YOURFOLDERNAME``` to the folder your LUA File is in
& for ```YOURLUAFILENAME``` you would change this to your LUA file name.

## LuiLoad

To use a custom HUD in your map you will also need to ```LuiLoad``` the Main HUD in CSC.

This doesn't need much explaining as its pretty straight forward just like the last section.
To do a ```LuiLoad``` you will do:
``` 
LuiLoad( "ui.uieditor.menus.hud.YOURFILENAME" );
```

Also take into account that like above if you have a custom folder inside the ```hud``` folder the you also need to reference that here in CSC

As Such:
``` 
LuiLoad( "ui.uieditor.menus.hud.YOURFOLDERNAME.YOURFILENAME" );
```
Again changing ```YOURFOLDERNAME``` to the folder your LUA File is in
& for ```YOURLUAFILENAME``` you would change this to your LUA file name.