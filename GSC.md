# Scripting Basics
## Change Starting Weapon

Want to use that shiny new gun as the starting weapon for your map/mod?
if so follow along!

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```map name.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath: 
```
startingWeapon = "YourWeapon";
weapon = getWeapon(startingWeapon);
level.start_weapon = (weapon);
```

Replace ```YourWeapon``` with the weapon file name of your choice. (Example: ar_standard)

Save the file, link your map/mod & enjoy your shiny new weapon!

## Change Mulekick Weapon Limit

Had enough of being limited to 3 weapons with Mulekick?
Let's change that!

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```map name.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath: 

```level.additionalprimaryweapon_limit = Your_Number;```

Change ```Your_Number``` to your desired weapon limit & you're finished.

Save the file, link your map/mod & enjoy your Changes!