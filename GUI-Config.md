This format of configuration is the same in all AGMPlugins.

The API it uses is dynamic and can read the Item stacks from the following format. Each item will need to use this format.
The values used here are default values that will be used if it is not specified.
```yaml
Material:
  # Material ID, A Material name or 'Custom_Head' & 'Player_Head'
  ID: STONE
  # For Legacy versions only, It will be generated automatically if you use material names from new material names.
  Data: 0
  # Used for 'Custom_Head' & 'Player_Head' will be explained in sections below.
  # If you are using 1.12.2 (The only legacy version we support) and 'Data' is missing this section will be read.
  Value: ""
  # Important section for 'Custom_Head' and explained there.
  UUID: ""

# The custom name, Supports '&' and '§' as color codes
Name: Default material name
# The item lore
Lore: []
# Glowing effect which is used for enchantments.
Glow: false
# Amount of items. It will support 2 formats:
# First a number like 1, 2, 3, ... 
# Second a range like 1-10 or 15-18 in which a random number (including both of them) will be selected by API
Amount: 1
# CustomModelData tag that has been added in 1.14+, You must use a not-negative number for it to work. It will only work in AGMCore 3.5+
CustomModelData: -1
```

## Custom Heads
This API will support custom heads that will use the following format example for the Material section, Other fields are the same.
This example is made from [this head](https://minecraft-heads.com/custom-heads/decoration/42592-diamond-gear) with this 'Give command' for 1.13-1.15
```json
/give @p minecraft:player_head{display:{Name:"{\"text\":\"Diamond Gear\"}"},SkullOwner:{Id:"b04b2f2e-fa3d-4b46-8c3c-a80cd1e65fec",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjgxOWFjZGIyMzEzYzEyOWJmNmFkMzQ1MjhkNDJhZGU3YjlhMmRmNjI3N2FkODRlN2I3NTFjOWY4OTk1NmRkYiJ9fX0="}]}}} 1
```
```yaml
Material:
  ID: Custom_Head
  Value: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjgxOWFjZGIyMzEzYzEyOWJmNmFkMzQ1MjhkNDJhZGU3YjlhMmRmNjI3N2FkODRlN2I3NTFjOWY4OTk1NmRkYiJ9fX0="
  UUID: "b04b2f2e-fa3d-4b46-8c3c-a80cd1e65fec"
```
As you can see the `Value` is filled with the long base64 `Value` found in the command and the `UUID` is filled with the `Id` in the command.
If the value is incorrect the texture won't be loaded, and if UUID is missing or is incorrect the previous head items will not be stackable the next time the item is generated.

## Player Head
Same as custom head only material section is important. Here is an example:
```yaml
Material:
  ID: Player_Head
  Value: "self"
```
If you set `Value` to `self` the head will use the player it is generated for otherwise it will be determined as a username and the head will be generated for that username.