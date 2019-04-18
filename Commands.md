# Essential Commands
This is a list of essentials commands made by players. The wiki is created from the understanding at a player level and is not a documentation by the developer. Each command with it's arguments will be briefly introduced followed by examples of usage.
A command always starts with an exclamation sign and a base command with arguments optionally followed by conditions and values.
```
![BaseCommand] <Argument> (Condition) <Value>
```
Commands can be typed in the Torch Console for server hosts or in the chat for players on the server. Additionally the commands can also be typed in the Torch chat interface.

One should always remember that these commands are powerful tools that affect blocks and grids on a server wide scale and should be used with caution.

## Blocks 
The blocks base command is used to manipulate a block's current configuration. Currently it only supports turning blocks on or off. To select which blocks are turned on or off a type or subtype name is used.

```
!blocks <State> (Condition) <Value>
```
### Definitions

* **State** - State is the desired state you wish to set the blocks in; `on` or `off`.
* **Condition** - Searchtype is the type of filter used to select the blocks to be manipulated; type or subtype.
  * `type <Value>` - Any block that match the specified type in `<Value>`. `<Value>` can be any type name.
  * `subtype <Value>` - Any block that match the specified sub-type in `<Value>`. `<Value>` can be any sub-type name.

### Examples

Example: Turn all landing gear blocks on.
```
!blocks on type LandingGear
```
Example: Turn all landing gear blocks of a specific subtype 'LargeBlockLandingGear' on.
```
!blocks on subtype LargeBlockLandingGear
```
Example: Turn all landing gear blocks off.
```
!blocks off type LandingGear
```
Example: Turn all landing gear blocks of a specific subtype 'LargeBlockLandingGear' off.
```
!blocks off subtype LargeBlockLandingGear
```



## Cleanup 
The cleanup base command is used to permanently delete (cleanup undesired) grids in the game world.

**WARNING**

Do not type `!cleanup` by itself, it will delete all grids. Make sure your commands are typed perfectly, or bad things will happen.

```
!cleanup <Argument> (Condition) <Value>
```

### Definitions

* **Argument** - Is the attribute you want to give your cleanup. It is suggested to always use `scan` before you do a `delete` to avoid permanently deleting your favorite grids (Ships & Stations).
  * `scan` - Find grids matching the given conditions. Returns the number of entities found in chat.
  * `delete` - Permanently deletes grids matching the given conditions. Returns the number of entities deleted in chat.
* **Condition** - The condition a grid should fulfill to be included in the cleanup.
  * `hastype <Value>` - Any grid with a block that matches the type specified in `<Value>`. `<Value>` can be any type name.
  * `notype <Value>` - Any grid that has no block that matches the type specified in `<Value>`. `<Value>` can be any type name.
  * `hassubtype <Value>` - Any grid that has a block that matches the sub-type specified in `<Value>`. `<Value>` can be any sub-type name.
  * `nosubtype <Value>` - Any grid that has no block that matches the sub-type specified in `<Value>`. `<Value>` can be any sub-type name.
  * `blockslessthan <Value>` - with block counts less than this. `<Value>` can be any integer.
  * `blocksgreaterthan <Value>` - with block counts greater than this. `<Value>` can be any integer.
  * `ownedby` - owned by the matching name. `<Value>` can be any owner name including 'nobody'.


### Examples

Example: This will tell you how many grids have the item subtype of Landing Gear that are Large. ( "LandingGear" is a TYPE, 
    "LargeBlockLandingGear" is a SUBTYPE )
```
!cleanup scan hassubtype LargeBlockLandingGear
```
Example: This will delete all grids that DO NOT contain the TYPE "LandingGear"
```
!cleanup delete notype LandingGear
```
Example: This will tell you how many grids contain less than 200 blocks.
```
!cleanup scan blockslessthan 200
```
Example: This will delete any grids that are not owned by any faction.
```
!Cleanup delete ownedby nobody
```

## Entities
The entities base command is used to manipulate entities in the game world. The `Find` argument is usually used to find an entity's ID which can then be used with the other commands; `stop` and `delete`. `Refresh` can be used to refresh all entities in visual range of the user.
```
!entities <Argument> (Value)
```

### Definitions

* **Argument** - Attribute is the attribute you want to give your entities.
  * `refresh` - Resyncs all entities for the player running the command. (fixes item desync/mismatches too!)
  * `find <Value>` - Find entities with the given `<Value>` in their name. `<Value>` can be any text.
  * `stop <Value>` - Stops an entity from moving. `<Value>` can be any entity ID.
  * `delete <Value>` - Permanently deletes an entity. `<Value>` can be any entity ID.
  

### Examples

Example: This will list all entities with the text "grid" in their name. This is useful in listing all grids that haven't been renamed. It's very useful when you name all your grids, so you can find grids you haven't named/made.
```
!entities find grid
```
Example: This command will find all entities with the text "cargo" in their name. So, if you renamed your Cargo Ship grid to something with cargo in the name, it would display the entity id of that grid.
```
!entities find cargo
```
Example: This is useful when you have already found the entity id number from the previous find command. Let's say you lost your ship, but it is still moving away from you. This will allow you to stop the entity's movement, making it easier to catch up to.
```
!entities stop 1234
```
Example: This will delete the entity with the entityid number given. Lost your ship, but don't want it anymore? Find your entityid and use this command to remove it from existence.
```
!entities delete 1234
```
# Original Contribution by zombiethoughts
List of commands
(All commands are typed using the Torch console or ingame using the chat feature.)
(Remove the quotes when using the commands in the example section)


-blocks              //Allows you to turn types and subtypes of blocks on or off.

     !on type        //Turns on blocks of type.              Example: "!blocks on type LandingGear"
     !on subtype     //Turns on blocks of subtype.           Example: "!blocks on subtype LargeBlockLandingGear"
     !off type       //Turns off blocks of type.
     !off suptype    //Turns off blocks of subtype.

Examples:

"!blocks off type LandingGear"

  --This will turn off all LandingGear

"!blocks off subtype LargeBlockLandingGear"

  --This will turn off only Landing Gear that is of the Large Block type.


-cleanup             //Cleans up grids depending on the arguments and conditions given.
                     //Do not type "!cleanup" by itself, it will delete all grids.
                     //Make sure your commands are typed perfectly, or bad things will happen.

     !cleanup        //Cleans up (removes) all grids. This will delete everything if no arguments are given.

        -Arguments

	    "scan"   //Find grids matching the given conditions.
            "delete" //Deletes grids matching the given conditions.

        -Conditions

            "hastype"		 //with a matching block type.
	    "notype"		 //that don't have the matching block type.
	    "hassubtype"	 //with a matching block subtype.
	    "nosubtype"		 //that don't have the matching block subtype.
	    "blockslessthan"	 //with block counts less than this.
	    "blocksgreaterthan"	 //with block counts greater than this.
	    "ownedby"		 //owned by the matching name.

Examples:

"!cleanup scan hassubtype LargeBlockLandingGear"

  --This will tell you how many grids have the item subtype of Landing Gear that are Large. ( "LandingGear" is a TYPE, 
    "LargeBlockLandingGear" is a SUBTYPE )


"!cleanup delete notype LandingGear"

  --This will delete all grids that DO NOT contain the TYPE "LandingGear"


"!cleanup scan blockslessthan 200"

  --This will tell you how many grids contain less than 200 blocks.

"!Cleanup delete ownedby nobody"

  --This will delete any grids that are not owned by any player.

-entities             //Manage entities

   Arguments

	"refresh"       //Resyncs all entities for the player running the command. (fixes item desync/mismatches too!)
	"stop"          //Stops an entity from moving.
	"delete"        //Deletes an entity.
	"find"          //Find entities with the given text in their name.


Examples:

"!entities find grid"

  --This will list all entities with the text "grid" in their name.
    This is useful in listing all grids that haven't been renamed.
    It's very useful when you name all your grids, so you can find grids you haven't named/made.

"!entities find cargo"

  --This command will find all entities with the text "cargo" in their name.
    So if you renamed your Cargo Ship grid to something with cargo in the name, it would display the entity id of that grid.

"!entities stop %number%" 

  --This is useful when you have already found the entity id number from the previous find command.
    Lets say you lost your ship, but it is still moving away from you.
    This will allow you to stop the entity's movement, making it easier to catch up to.

"!entities delete %number%"

  --This will delete the entity with the entityid number given.
    Lost your ship, but don't want it anymore?
    Find your entityid and use this command to remove it from existence.


Player Commands:

"!say"			//Say a message as the server.
"!tp"			//Teleport from here to there.
"!tpto"			//Teleport directly to there.
"!w"			//Send a private message to another player. (whisper)
"!kick"			//Kick a player from the server. (Temporary ban, 20minutes or until server restart, !unban will not work on a kicked player)
"!ban"			//Bans a player.
"!unban"		//UnBans a player.
"!motd"			//Shows the server's Message of the Day.


Examples:

None needed except teleport and whisper command?



"!say This is a test"   //Message will show the sender as server.

"!kick username"	//Kicks the user for 20 minutes or until server restart. (Temp ban)
"!ban username"		//Bans user until unbanned.
"!unban username"	//Unbans a banned user. Does not work with the temporary ban from !kick.


"!tp me you"		//Teleports the user 'me' to the user 'you'
"!tp you me"		//Reverse the names for opposite effect. Teleports the user 'you' to 'me'

"!tpto you"		//Teleports the user 'me' to the user 'you' without writing 'me'
"!tpto you me"		//Teleports the user 'me' to the user 'you'. This is the same as !tp with the parameters reversed

"!w username message"   //Sends a private message to the user.