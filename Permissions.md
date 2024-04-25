Flan offers various toggable permissions for claim. Here is the list of currently implemented permissions:

| Name        | Description           |
| ------------- |:-------------:|
| EDITCLAIM | Gives permission to edit (resize, delete...) the claim | 
| EDITPERMS | Gives permission to change the claims permissions | 
| EDITPOTIONS | Gives permission to edit the claims potion effect. Handle with care cause the potions are unrestricted |
| BREAK | Permission to break blocks in the claim | 
| PLACE | Permission to place blocks in the claim | 
| OPENCONTAINER | Permission to open containers | (chest, furnace etc.) | 
| INTERACTBLOCK | Generic block interaction permission for all blocks not already covered |
| ANVIL | Permission to use anvils | 
| BED | Permission to use beds | 
| BEACON | Permission to use beacons | 
| DOOR | Permission to use doors | 
| FENCEGATE | Permission to use fence gates | 
| TRAPDOOR | Permission to use trapdoors | 
| BUTTONLEVER | Permission to trigger levers and buttons | 
| PRESSUREPLATE | Permission to trigger pressure plates | 
| NOTEBLOCK | Permission to change noteblocks | 
| REDSTONE | Permission to change redstone components | 
| JUKEBOX | Permission to insert/take music discs | 
| ENDERCHEST | Permission to use enderchests | 
| ENCHANTMENT | Permission to use enchanting tables | 
| ITEMFRAMEROTATE | Permission to rotate items in item frames | 
| LECTERNTAKE | Permission to change books in a lectern | 
| ENDCRYSTALPLACE | Permission to place end crystals | 
| TARGETBLOCK | Permission to trigger target blocks | 
| PROJECTILES | Permission to let shot projectiles | interact with blocks (e.g. arrow on button) | 
| TRAMPLE | Permission to enable block trampling | (farmland, turtle eggs) | 
| FROSTWALKER | Permission to allow frostwalker in claims |
| PORTAL | Permission to use nether portals | 
| RAID | Permission to trigger raids in claim. Wont prevent raids (just) outside | 
| BOAT | Permission to sit in boats | 
| MINECART | Permission to sit in minecarts | 
| BUCKET | Permission to take liquids with buckets | 
| ENDERPEARL | Permission to use enderpearls | 
| CHORUSFRUIT | Permission to eat chorus fruits | 
| ANIMALINTERACT | Permission to interact with animals | (e.g. shearing sheeps) | 
| HURTANIMAL | Permission to hurt animals | 
| XP | Permission to pick up xp orbs | 
| TRADING | Permission to trade with villagers | 
| ARMORSTAND | Permission to interact with armor stands | 
| BREAKNONLIVING | Permission to break things like minecarts or armor stands | 
| DROP | Allow the drop of items | 
| PICKUP | Allow the pickup of items | 
| FLIGHT | Allow non creative flight | 
| CANSTAY | Allow players to enter your claim | 
| TELEPORT | Allow player to teleport to your claim home position |
| NOHUNGER | Disable hunger |
| CLAIMMESSAGE | Permission to edit the enter/leave message of the claim |
| ARCHEOLOGY | Permission to brush blocks in the claim |

| Global Permissions Only        | Description           |
| ------------- |:-------------:|
| HURTPLAYER | Permission to hurt other players | 
| EXPLOSIONS | Toggle explosions in claim | 
| WITHER | Toggle wither breaking blocks in claim | 
| ENDERMAN | Allow enderman picking and placing blocks | 
| SNOWGOLEM | Allow snowgolems snowlayer | 
| FIRESPREAD | Toggle firespread in claim | 
| WATERBORDER | Toggle water crossing claim borders | 
| PISTONBORDER | Toggle piston pull/push across claim borders | 
| MOBSPAWN | Prevent hostile mobspawn in claim | 
| ANIMALSPAWN | Prevent other spawn in claim | 
| LIGHTNING | Allow lightning to affect claims e.g. set blocks on fireor affect animals (mobs are excluded) |
| LOCKITEMS | If items should be locked on death |
| FAKEPLAYER | If fake players are allowed to interact in the claim. Some mods use the players uuid for the fake player uuid. For those mods this permission does nothing (e.g. ComputerCraft turtles are player bound) |

## Custom Permissions:

Starting with version 1.10.0 all permissions are moved to a datapack system.
This allows to very easily add custom permissions.
The directory for permissions is located under `/data/<namespace>/claim_permissions`. For some examples refer to https://github.com/Flemmli97/Flan/tree/1.20.1/common/src/generated/resources/data/flan/claim_permissions  
Do note that without doing anything further simply having the permissions will not do anything. One way to utilize the custom permissions without coding it in is via the config e.g. with assigning items to them in `customItemPermission`.