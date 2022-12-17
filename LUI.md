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

![image](https://user-images.githubusercontent.com/114828812/193947036-fa4e3ac1-f222-490d-af13-95ad04f895e6.png)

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

# How To Position Your Widgets/Elements
## Positioning A Widget

To position your widget on screen you would do as shown below:

```
local YOURWIDGET = CoD.YOURWIDGETFILENAME.new(HudRef, InstanceRef)
YOURWIDGET:setLeftRight(false, true, -300, 0)
YOURWIDGET:setTopBottom(false, true, -120, 0)
HudRef:addElement(YOURWIDGET)
HudRef.YOURWIDGETFILENAME= YOURWIDGET
```
Obviously changing ```YOURWIDGET``` to a short version of ```YOURWIDGETFILENAME``` & changing ```YOURWIDGETFILENAME``` to your LUA file name.

So this is where many people get confused, so pay attention!
Earlier we spoke about using [LUI Editor](https://github.com/i-Dypsy/bo3-wiki/wiki/LUI#lui-editor) to get the position of your widgets/elements on screen.

This is where using [LUI Editor](https://github.com/i-Dypsy/bo3-wiki/wiki/LUI#lui-editor) comes in handy. If you open LUI Editor, select ```Create New Element``` and set the anchors and on Left & Top to ```false```, while having Right & Bottom as ```true```, and have the exact same placements as above then there will be a red box that is positioned in the bottom right of the screen as shown below:

![LUI-Editor 05_10_2022 00_13_31](https://user-images.githubusercontent.com/114828812/193947389-6668a7b3-5e7d-4a1a-9e8b-970b2d5afd52.png)

This red box is the size of your Widget/Element.
So in game anything you make such as a ```UIImage``` or ```UIText``` element in ```YOURWIDGETFILENAME``` will show up in this space.

From now on we will call this file our ```Container``` as its now our file that houses all the things we want to display.

## Positioning A Widget Within A Widget

Positioning a widget within a widget is simple after some understanding.

Above I showed you how to position a element. Lets say you have 2 LUA files lets call them ```file A``` & ```file B``` from now on.

So ```file A``` is the file you done a ```require``` for in your Main HUD File, and ```file B``` is the file that has a ```UIImage``` element inside of it.

So inside of ```file A``` we need to set the ```Widget``` size but a little different this time.
```
Widget:setLeftRight(true, false, 0, 300)
Widget:setTopBottom(true, false, 0, 120)
```
So what we've done here is Anchor the ```Widget``` to the Left & Top of the ```Container``` like we discussed above.
We have also set the Right & Bottom to ```false``` while having Left & Top as ```true```.

We have given the Right & Bottom the opposite of what our ```Containers``` placements are.
This makes our ```Widget``` file as big as the ```Container```.

You can use [LUI Editor](https://github.com/i-Dypsy/bo3-wiki/wiki/LUI#lui-editor) to figure this out by just creating a new element while having your ```Container``` selected as such:
![LUI-Editor 05_10_2022 00_46_24](https://user-images.githubusercontent.com/114828812/193950432-d827e36d-d6b0-4f18-a06f-4ffcf8fb3277.png)
I now have 2 different elements in [LUI Editor](https://github.com/i-Dypsy/bo3-wiki/wiki/LUI#lui-editor) that are both the same size.

That will be my ```Container``` & ```Widget``` files sizing done!

Then this is where  ```file B``` comes into play, you then use the program of your choice from the 2 available above to get the placements of 
```file B``` inside of ```File A```.

Lets say I want ```file B``` to display at a certain point in ```file A```, I would then repeat what I did above to get the placements but make the Anchors set to Left & Top of ```true``` and Right & Bottom to ```false``` and make sure that my placements are exactly where I want my ```file B``` contents to show.

```file B``` will need its own ```Widget``` sizing like how ```file A``` did above. 

Don't forget to ```require``` your ```file B``` like we showed [Here](https://github.com/i-Dypsy/bo3-wiki/wiki/LUI#requiring-in-lua)

You can learn more by using [LUI Editor](https://github.com/i-Dypsy/bo3-wiki/wiki/LUI#lui-editor) yourself & testing things out to get comfortable with the way LUA handles Anchors and Placements.

# Subscribing
## Subscribing To Models

Subscribing to models is very simple, you can easily subscribe to a model like shown below:

```
Widget:subscribeToModel(Engine.GetModel(Engine.GetModelForController(InstanceRef), "CurrentWeapon.ammoInClip"), function(ModelRef)
    local ammo = Engine.GetModelValue(ModelRef)

    if ammo ~= nil then
        Widget.ammo:setText(Engine.Localize(ammo))
    end
end)
```

What this does is subscribe to the given model and display information that is stored in that model.
So this one above for example will display the ammo I have in my weapons clip & update every time the Value changes.

## Subscribing To Element Models

Subscribing to element models is very simple just like above, you can easily subscribe to an element model like shown below:

```
Widget.icon:linkToElementModel(Widget, "CurrentWeapon.viewmodelWeaponName", true, function (ModelRef)
   HudRef:updateElementState(Widget, {name = "model_validation", menu = HudRef, controller = InstanceRef, modelValue = Engine.GetModelValue(ModelRef), modelName = "CurrentWeapon.viewmodelWeaponName"})
end)
```

What this does is subscribe to the given element model and display information that is stored in that model.
So this one above for example will display the weapon icon & update every time the weapon changes.

# Models

## All `CurrentWeapon.` Models

`currentWeapon.usingOffhand`

`currentWeapon.weaponOverEnemy`

`currentWeapon.currentShotCharge`

`currentWeapon.clipMaxAmmo`

`currentWeapon.ammoStock`

`currentWeapon.weapon`

`currentWeapon.equippedWeaponReference`

`currentWeapon.viewmodelWeaponName`

`currentWeapon.weaponReticle`

`currentWeapon.lockOnWidget`

`currentWeapon.lockedOnEnemy`

`currentWeapon.lockedOnEnemyTeamHacking`

`currentWeapon.lockedOnEnemyTeamTargetting`

`currentWeapon.lockedOnEnemyTimeRemaining`

`currentWeapon.aatIcon`

`currentWeapon.ammoInClip`

`currentWeapon.ammoInDWClip`

`currentWeapon.weaponName`

# Stock Black Ops III LUA Files

## Obtaining Stock LUA Files

Stock LUA files can be very helpful in learning Black Ops III's LUA functions & coding.
Obtaining stock LUA files from Black Ops III is no hard process and many of you have probably already come across them.

To obtain any LUA file from Black Ops III follow the steps below:

**1**) Load Black Ops III and depending on what you want to export you'll need to load the specific map that uses the LUA you want to export.

**2**) Load Greyhound which can be downloaded from [Here.](https://github.com/Scobalula/Greyhound)

**3**) Once Greyhound is loaded click "Settings".

![settings](https://user-images.githubusercontent.com/114828812/207642054-e18c9661-1fc0-4472-9baf-c8711b6a86a0.png)

**4**) Make sure that "Load 'Raw Files' from the game" is checked like below:

![image](https://user-images.githubusercontent.com/114828812/207642421-cfa6dac4-6e02-41fd-a4f9-f279b89e39fa.png)

**5**) Click "Load Game" in Greyhound and then you should see "Rawfile" assets are now loaded.

**6**) Now export the files you want and they will be in the Greyhound "exported_files\black_ops_3\xrawfiles\ui" folder.

**Thanks to Scobalula for his Applications!**

## Decompiling Stock Files

Below I have written a step by step guide for decompiling stock Black Ops III LUA files but I have also provided a download for **ALL**
decompiled stock LUA files available in Black Ops III.

You can download my decompiled stock Black Ops III LUA files [Here.](https://mega.nz/file/evpy1RQL#iPYQoF_Us9SN8kLI2_o85Lh7dlAfm6xaQTGJjIi9Uqk)

**1**) Firstly download JarikCoding's LUA Decompiler [Here.](https://mega.nz/file/zz4zBBLa#j1eBuMwely8nguSPxkwtv5w9UYcQTmC_Fxwu5SWcUWU)

**2**) Extract the decompiler and place the folder whereever you would like.

**3**) Find your exported **.LUAC/.LUA** file that you exported using Greyhound.

**4**) Lastly drag your exported file onto the CoDLuaDecompiler.exe and let the application do its thing. Press Enter once it tells you to and now you have decompiled your LUA file into a editable/readable **.Dec** file.

**5**) Congrats, now you can use your decompiled file in Black Ops III and make edits as you wish.

**Thanks to JarikCoding for his LUA Decompiler!**

# Custom Utilities

## What Are Utils?

Since L3akmod released people such as **LilRifa**, **MikeyRay** & **JarikCoding** have released Utility files that make scripting in LUA not only cleaner but more efficient! These Utils can help to shorten file length and other things.

When using Utils you have to require them in the file you want to use them in, so for example:

`require("ui.utils.T7FontLoader")`

## Utils & What They Do

### LilRifa's Subscription Utils

**LilRifa** publicly released a Subscription Util File that houses the following functions:

`SubscribeToVisibilityBitAndUpdateElementState`

`SubscribeToModelAndUpdateState`

`LinkToElementModelAndUpdateState`

`SubscribeToModelByName`

These are pretty self explanatory but essentially what they do is Subscribe to different models such as **Element Models** & **Standard Models** for example & update the current state of the Models.

Example Of 2 functions being used:

`LilrifaUtils.SubscribeToModelAndUpdateState(InstanceRef, HudRef, HudRef.Score, "hudItems.playerSpawned")`

`LilrifaUtils.SubscribeToVisibilityBitAndUpdateElementState(InstanceRef, HudRef, HudRef.Score, Enum.UIVisibilityBit.BIT_HUD_VISIBLE)`

You can download LilRifa's Subscription Utils [Here.](https://mega.nz/file/j6YjyBDK#iCx8RKtMmZNK8XRm6jF676pWZGA5sLh2Lc7xSW3Ow7o)

### MikeyRay's FontLoader Util

**MikeyRay** publicly released a FontLoader Util File that loads any custom font that you use inside your LUA to stop any jittering or slowness caused from loading fonts only when they are first seen.

This is something I use personally and would advise anyone to use when doing LUA with custom fonts.

Example Of the FontLoader being used:

`FontLoader(self, {"mwii/primary_light", "mwii/primary_regular", "mwii/primary_bold"})`
 
This gets the font from the specified path and loads them through the function of FontLoader. 
FontLoader creates a Text Element off screen and sets text using each font listed to make sure that each font is loaded before even being seen.

This totally avoids issues including jittering and or slowness like stated earlier.

You can download MikeyRay's FontLoader Util [Here.](https://mega.nz/file/qiJHXKIS#Sr5Pno7ofbRLVAlpnToC5KvttGVJ2CLqi9NhmdoacTY)