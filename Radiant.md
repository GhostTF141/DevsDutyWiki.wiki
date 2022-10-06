# Essential
## Fixing Dog Rounds

You may have noticed that when a dog round starts, no dogs spawn in the map and the rounds will not advance anymore.
This is because the actor for the dogs is not in radiant.
To find the actor for the dogs, open you entity browser & navigate to 

```Actor - Spawner_Zm_Factory - Zombie_dog``` 

and place it in your map.

![dog_actor](https://user-images.githubusercontent.com/76749569/193960949-cc360de8-f151-47c5-aec8-d00f81997865.png)
![dog_actor_rad](https://user-images.githubusercontent.com/76749569/193961235-84b5bf11-61ff-4035-a712-0a9de7a79901.png)

The following default KVP's on the actor will need to be edited to these values:
```
PROPERTY       VALUE
ALERTONSPAWN - FALSE
MAKEROOM     - TRUE
TARGETNAME   - special_dog_spawner
```

These KVP's below are user defined so are not on the list by default and need to be added by clicking the ```Add KVP``` button on the bottom right:
```
PROPERTY            VALUE
SCRIPT_FORCESPAWN - 1
SCRIPT_NOTEWORTHY - zombie_dog_spawner
```

# Quality Of Life
## Adding Widows Wine Machine

In Black Ops III Mod Tools, Alot of things were not included. Such as a prefab for the Widows Wine Perk Machine.
This means that without this prefab you couldn't use Widows Wine in your maps.

![image](https://user-images.githubusercontent.com/114828812/193956866-48adee46-943c-4f14-a950-a79d4fac943c.png)

You can download the prefab for Widows Wine [Here](https://mega.nz/file/LvgWkB7A#bB_6T621NTbFa_bd-F7gofW0G93YvE5odMkU_yAXPDA).

## Adding Deadshot Daiquiri Machine

In Black Ops III Mod Tools, Alot of things were not included. Such as a model for the Deadshot Daiquiri Perk Machine.
This means that without this model you couldn't see the Deadshot Daiquiri Machine in Radiant.

Well you don't have to worry about doing all the work to get this in radiant as we've very kindly done it for you!

![image](https://user-images.githubusercontent.com/114828812/194184482-d7ce1fa8-038c-42c4-8637-56e5b3d4ce00.png)

You can download the model for Deadshot Daiquiri [Here](https://mega.nz/file/i6hUDAjA#KIX47NtVWA_snHTEUTd_ycUw-3BEkkKR2ooxywo1eF8).