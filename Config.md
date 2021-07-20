Most config values should be self explanatory but here is still an overview what they do

| Name        | Description           |
| ------------- |:-------------:|
| startingBlocks | Amount of claim blocks every player starts with. default 500 |
| maxClaimBlocks | Max claim blocks players can have with time. default 5000. Set to -1 to disable the need for claim blocks |
| ticksForNextBlock | Time in ticks it take to get one claim block. default 1200. Resets if player relogs |
| minClaimsize | Minimum blocks for a claim to be created. default 100 |
| defaultClaimDepth | Initial depth of a claim. default 10 |
| ignoredBlocks | Add block registry names here that should be ignored when doing permission checks (e.g. grave stones). Also accepts modid so e.g. "minecraft" will ignore all blocks from minecraft |
| ignoredEntities | Add entitiy registry names here that should be ignored when doing permission checks. Also accepts modid so e.g. "minecraft" will ignore all entities from minecraft |
| lenientBlockEntityCheck | If false every tile entity defaults to the OPENCONTAINER flag. If true only inventory type tile entitys count towards it. default false |
| blockEntityTagIgnore | Add keys here that when a blockentity contains that key it will be ignored for permission check. Only the base will be considered: If A,B are NBT and A={Foo=1} and B={Nested:{Foo=2}} and the config contains "Foo" then only A will be detected |
| entityTagIgnore | Add keys here that when an entities scoreboard tags contains that key it will be ignored for permission check |
| blacklistedWorlds | List of worlds to disable claiming. default [] |
| worldWhitelist | Change blacklist to whitelist. default false |
| allowMobSpawnToggle | Allows claims to turn mobspawning on/off. Removed with 1.4.0+ |
| claimingItem | Specify the claiming item. default minecraft:golden_hoe |
| inspectionItem | Item to inspect a block. default minecraft:stick |
| claimDisplayTime | Time in ticks to display any claims triggered by any means. default 1000 |
| permissionLevel | Permission level to execute admin commands. default 2 |
| defaultGroups | Set default permission groups each claim will have. The default value should be pretty self explanatory |
| globalDefaultPerms | Define per world permission that apply globally here. See below for more information |
| enableLogs | Enable various logging messages. default false |
| sellPrice | Define sell price of one claim block. Needs gunpowder currency mod. -1 = Disabled |
| buyPrice | Define buy price of one claim block. Needs gunpowder currency mod. -1 = Disabled |
| lockDrops | If drops should be locked for other players when a player dies |
| dropTicks | Time in ticks drops will remain unlocked when a player uses the /flan unlockDrops command |
| inactivityTimeDays | Time in days a player has to be inactive for his claims to be deleted
| inactivityBlocksMax | Maximum claimblocks a player can have for his claims to be deleted

Since flan is server side the lang config is server side too.

### Global Permission
Version 1.1.0+ offer the option to define permissions per world that will be applied globally regardless of claims with only exception of admin claims.

If a permission is defined as global that permission will be checked before individual claim permission and claim permission will be ignored. This makes it e.g. possible to disable PvP on the server and allow it only in admin defined areas.\
For the MOBSPAWN permission to work allowMobSpawnToggle needs to be true (only for version 1.4.0 below).\
To specify every dimension use "*" instead of "<dimension key>".

For version <= 1.4.0 only false and true are accepted.
ALLTRUE and ALLTRUE override claim permission (except admin claims) meaning if that is used that permission will be applied to the whole world while
FALSE and TRUE only apply to outside claims.
Admins using /flan adminMode are excempted from this.

To define global permission edit your the globalDefaulPerms in your config to something like this:

```json
"globalDefaultPerms": {
    "<dimension key>": {
      "<permission name>": ALLFALSE|ALLTRUE|FALSE|TRUE
      ...
    }
    ...
  }
```

Example value here.
Players will never be able to open containers and hurt each other in the overworld and explosions are disabled unless a claim allows it. 
In the nether they will not be able to open doors and will always are able to use anvils:
```json
"globalDefaultPerms": {
    "minecraft:overworld": {
      "OPENCONTAINER": ALLFALSE,
      "HURTPLAYER": ALLFALSE,
      "EXPLOSIONS": FALSE
    },
    "minecraft:the_nether": {
      "DOOR": ALLFALSE,
      "ANVIL": ALLTRUE
    }
  }
```