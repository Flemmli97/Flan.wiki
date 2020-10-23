Most config values should be self explanatory but here is still an overview what they do

| Name        | Description           |
| ------------- |:-------------:|
| startingBlocks | Amount of claim blocks every player starts with. default 500 |
| maxClaimBlocks | Max claim blocks players can have with time. default 5000. Set to -1 to disable the need for claim blocks |
| ticksForNextBlock | Time in ticks it take to get one claim block. default 1200. Resets if player relogs |
| minClaimsize | Minimum blocks for a claim to be created. default 100 |
| defaultClaimDepth | Initial depth of a claim. default 10 |
| blacklistedWorlds | List of worlds to disable claiming. default [] |
| worldWhitelist | Change blacklist to whitelist. default false |
| claimingItem | Specify the claiming item. default minecraft:golden_hoe |
| inspectionItem | Item to inspect a block. default minecraft:stick |
| claimDisplayTime | Time in ticks to display any claims triggered by any means. default 1000 |
| permissionLevel | Permission level to execute admin commands. default 2 |
| enableLogs | Enable various logging messages. default false |

Since flan is server side the lang config is server side too.