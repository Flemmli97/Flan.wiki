This page is both for datapack and mod devs that want to add more integration with flan.

Starting with version 1.10.0 all permissions are moved to a datapack system.

> [!NOTE]
> If you are on mc versions 1.21.1 below the directory has NO `flan` prefix!  
> So `/data/<namespace>/claim_permissions` instead of `/data/flan/<namespace>/claim_permission`. Old one also uses plural form!
> And `data/<namespace>/claim_interactions_override` instead of `data/flan/<namespace>/claim_interactions_override`
> If you are using the datagenerator make sure to select the correct version!
> Mods using datagen can simply rerun that

You can view all builtin permissions provided by flan under [BuiltinPermission](https://github.com/Flemmli97/Flan/blob/HEAD/common/src/main/java/io/github/flemmli97/flan/api/permission/BuiltinPermission.java)

If you are a mod developer it is recommended to use `datagen` instead of writing json manually. Flan has `DataProviders` you can use.
Simply extend `ClaimPermissionProvider` or `ClaimPermissionProvider` for that

# Custom Permissions

To create a custom permission simply create a datapack with a permission `.json` located under `/data/flan/<namespace>/claim_permission`. 

For some examples refer to https://github.com/Flemmli97/Flan/tree/HEAD/common/src/generated/resources/data/flan/claim_permission.  
The id of the permission then will be `<namespace>/file_name`

You can generate one [here](https://flemmli97.github.io/misode.github.io/flan/permission/)

Permissions have following format:
```json
{
  "default_value": <true | false>, // Default value this permission should have
  "global": <true | false>, // Whether this permission is global or not. Global permissions are actions without a player or that should not be changeable through player groups (e.g. Wither block breaking permission)
  "gui_item": {
    "id": <item>, // The item used in the gui
  },
  "order": <int>, // An ordering for the gui. Permissions are sorted in ascending order there
  "required_mod": <mod> // Optional. Only useful if you ship your thing in some larger context where the mod MIGHT not be present
}
```

Simply creating a permission is not enough though as that permission will just sit there doing nothing. 

Mod devs can call
```java
ClaimHandler#canInteract(ServerPlayer player, BlockPos pos, ResourceLocation permission)
```
in their code when they want to check if a player can do some action at the given position. `permission` should use the id of the created permission.

For datapack devs one way to utilize the newly created permission is to add an interaction override file to your datapack.

# Interaction Override

Common interactions can be assigned new permission based on the value they are using.  
This is done by defining an `.json` under `data/flan/<namespace>/claim_interactions_override`.  

You can generate one [here](https://flemmli97.github.io/misode.github.io/flan/override/)

The file has following format:
```json
{
  "type": <type>, // Type of interaction
  "values": [
    {
      "entry": <value>, // The value this represents
      "permission": <permission> // The newly assigned permission to the value
    },
    ...
  ]
}
```

Following interactions can be affected
* Left clicking a block: `flan:block_left_click`
* Right clicking a block: `flan:block_interact`
* Right clicking with an item: `flan:item_use`
* Attacking an entity: `flan:entity_attack`
* Right clicking an entity: `flan:entity_interact`