# Scripting Basics
## Change Starting Weapon

Want to use that shiny new gun as the starting weapon for your map/mod?
if so follow along!

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```mapname.gsc``` file.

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

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```mapname.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath: 

```level.additionalprimaryweapon_limit = YourNumber;```

Change ```YourNumber``` to your desired weapon limit & you're finished.

Save the file, link your map/mod & enjoy your Changes!

## Change Player Starting Points

Had enough of only having 500 points when spawning in your map while testing?
Then here you go!

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```mapname.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath: 

```level.player_starting_points = 500000;```

Change ```500000``` to your desired points amount & you're finished.

Save the file, link your map/mod & enjoy your Changes!