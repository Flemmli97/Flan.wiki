## Potion Effects

Version 1.5.0+ adds the ability to make claims apply potion effects to players inside them.
Add potion effects through the claim menu.

Syntax for valid effects are \<potion id\>;\<amplifier\>

e.g. minecraft:regeneration;1

The ability to add potion effects is a permission so its possible to enable it for all players. 
Keep in mind though that the potions are not restricted so this shouldn't be done in most of the cases.

## Disabling/Perma enabling permissions

You can disable/enable permissions and make it so players are not able to change it. See [Config](https://github.com/Flemmli97/Flan/wiki/Config#global-permission) for that

## Admin claims

Admin claims are claims only admin can modify. They also don't abide by the locked permissions set in the configs and override those
values. 
\
Use /flan setAdminClaim true to change a claim into an admin claim. Using false will change it back and give that claim to the
person who executed that command.