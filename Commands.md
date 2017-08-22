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

  --This will delete any grids that are not owned by any faction.
