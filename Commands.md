## List of commands Flan offers in form of /flan <command name>:

|Command | Description
|----|:----|
help <page> | (For now) Shows all available commands
menu| when standing in a claim you have permissions for opens the claim menu
claimInfo| prints infos about the claim you're standing in
delete| deletes the current claim
deleteAll| deletes all your claims (you need to double type to confirm it so no accidents)
deleteSubClaim| deletes the current subclaim
deleteAllSubClaims| deletes all subclaim of the current claim
list| lists all claims you have. if op also gives ability to list other players claims
switchMode| switch between normal and subclaim mode
group add\|remove \<name\> | adds/removes the group with that name. Also editable via the claim menu.
group players add\|remove \<player\> [overwrite]| adds/remove a player to the group. if overwrite then will overwrite the players current group else does nothing. Also editable via the claim menu.
transferClaim \<player\>| gives ownership of the claim to the specified player. only works if you're the claim owner
addClaim \<x y z\> \<x y z\>| creates a claim with the given positions. same as using the claim tool
permission {global \| (group \<name\>) \| (personal \<name\>)} <permission> true \| false \| default| sets global/group/personal permissions. Also editable via the claim menu (for group perm right click on the group in the menu)
personalGroups | Opens the gui to edit personal groups
sellBlocks <amount> | Sells <amount> claimblocks 
buyBlocks <amount> | Buys <amount> claimblocks 
trapped | If in a claim not owned by the player attempts to teleport the player out of it after 5 seconds

## Admincommands (in form /flan <command> too):

|Command | Description
|----|:----|
reload| reloads the config ingame
adminMode| switches to admin mode ignoring all claims
readGriefPreventionData| parses data from the GriefPrevention plugin to Flan
setAdminClaim| sets a claim to an admin claim
listAdminClaim| lists all admin claims in the current world
adminDelete [all \<player\>]| force deletes the current claim or deletes all claims from the specified player
giveClaimBlocks \<amount\>| gives a player additional claim blocks