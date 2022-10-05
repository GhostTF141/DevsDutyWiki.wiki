# Scripting Basics
## Change Starting Weapon

Want to use that shiny new gun as the starting weapon for your map/mod?
if so follow along!

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```mapname.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath:

```level.start_weapon = GetWeapon("YourWeapon");```

Replace ```YourWeapon``` with the weapon file name of your choice. (Example: ar_standard)

Save the file, link your map/mod & enjoy your shiny new weapon!

## Change Mulekick Weapon Limit

Had enough of being limited to 3 weapons with Mulekick?
Let's change that!

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```mapname.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath: 

```level.additionalprimaryweapon_limit = 3;```

Change ```3``` to your desired weapon limit & you're finished.

Save the file, link your map/mod & enjoy your changes!

## Change Player Starting Points

Had enough of only having 500 points when spawning in your map while testing?
Then here you go!

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```mapname.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath: 

```level.player_starting_points = 500000;```

Change ```500000``` to your desired points amount & you're finished.

Save the file, link your map/mod & enjoy your changes!

## Adding Spare Change

Do you want some extra points when going prone in front of a perk machine?

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```mapname.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath: 

```level thread zm_perks::spare_change();```

If not already there, the using for ```_zm_perks.gsc``` is ```required``` at the top of your ```mapname.gsc``` or an Unresolved external error will happen.

```#using scripts\zm\_zm_perks;```

Save the file, link your map/mod & enjoy your spare change!

# Scripting Essentials
## Fixing Powerlag

Go to ```BlackOps3Root/usermaps/MAPNAME/scripts/zm``` and open the ```mapname.gsc``` file.

Find this line: ```zm_usermap::main();```

Add the following underneath: 

```level thread fix_powerlag();```

Then at the bottom of your file add the following:

```
function fix_powerlag()
{
    // Add other hintstrings as new entries into this array, if you have lag/freezing with them at any point after game start
    string_array = [];
    string_array[0] = &"ZOMBIE_PERK_ADDITIONALPRIMARYWEAPON";
    string_array[1] = &"ZOMBIE_PERK_DEADSHOT";
    string_array[2] = &"ZOMBIE_PERK_DIVETONUKE";
    string_array[3] = &"ZOMBIE_PERK_DOUBLETAP";
    string_array[4] = &"ZOMBIE_PERK_FASTRELOAD";
    string_array[5] = &"ZOMBIE_PERK_JUGGERNAUT";
    string_array[6] = &"ZOMBIE_PERK_MARATHON";
    string_array[7] = &"ZOMBIE_PERK_PACKAPUNCH";
    string_array[8] = &"ZOMBIE_PERK_PACKAPUNCH";
    string_array[9] = &"ZOMBIE_PERK_PACKAPUNCH_AAT";
    string_array[10] = &"ZOMBIE_PERK_PACKAPUNCH_AAT";
    string_array[11] = &"ZOMBIE_PERK_QUICKREVIVE";
    string_array[12] = &"ZOMBIE_PERK_QUICKREVIVE";
    string_array[13] = &"ZOMBIE_PERK_WIDOWSWINE";
 
    // If string has cost connected to it via &&1, remember to add it here with same array number as before
    // If there is no cost, just add cost_array[number] = undefined;
    cost_array = [];
    cost_array[0] = 250;
    cost_array[1] = 500;
    cost_array[2] = 750;
    cost_array[3] = 1000;
    cost_array[4] = 1250;
    cost_array[5] = 1500;
    cost_array[6] = 1750;
    cost_array[7] = 2000;
    cost_array[8] = 2250;
    cost_array[9] = 2500;
    cost_array[10] = 2750;
    cost_array[11] = 3000;
 
    // Spawn a trigger, register the string via setting it onto this trigger, then delete after done fully
    string_trigger = Spawn( "trigger_radius", (0, 0, 0), 0, 16, 16 );
    for(i = 0; i < string_array.size; i++)
    {
        if(!isDefined(cost_array[i]))
            string_trigger SetHintString(string_array[i]);
        else
            string_trigger SetHintString(string_array[i], cost_array[i]);
        // Just so all the strings are not registed at once
        WAIT_SERVER_FRAME;
    }
    string_trigger delete();
}
```
Powerlag is cause by turning on the power and all hintstrings loading for the perk machines and everything else at the exact same time which cause the "lag" you experience.

This will be sure to fix that!

Save the file, link your map/mod & enjoy your lag free gameplay!

# Additional Features
## Black Ops 4 Max Ammo

Want Max Ammo to be more useful?

In Black Ops III when you pick up a max ammo it only refills your weapons stock ammo.

However this all changed in Black Ops 4, Since Black Ops 4 Max Ammo has always refilled not just your stock but also your weapons clip ammo!

To begin with head over to: ```BlackOps3Root/usermaps/MAPNAME/scripts/zm```

Put the ```_zm_powerup_full_ammo.gsc``` inside this folder.

Then head to: ```BlackOps3Root/usermaps/MAPNAME/zone_source``` & open the ```mapname.zone``` file.

Copy and paste this: ```scriptparsetree,scripts/zm/_zm_powerup_full_ammo.gsc``` into your zone file.

Now for the last part head over to: ```BlackOps3Root/zone_source/all/assetlist``` and open the ```zm_levelcommon.csv``` file.

Go to line 7071 & change this: 

```scriptparsetree,scripts/zm/_zm_powerup_full_ammo.gsc``` 

To this:

```//scriptparsetree,scripts/zm/_zm_powerup_full_ammo.gsc```

Save the files, link your map/mod & enjoy the extra clip ammo!

You can download the script [Here](https://mega.nz/file/K6JBgBSK#nFagRxBKt4Q40HtjlhehCzI7pf66_ZPgTUUUp-3xGlA)
