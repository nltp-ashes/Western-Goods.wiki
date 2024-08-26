# Overview

In this guide, I will explain how to extend the Procedural Guides system.

Procedural Guides is the name given to a feature in Western Goods : the ability to make any NPC a guide (as in fast travel), with minimal effort.

---

# Turning an NPC into a guide

## Getting the character description ID

To add the guide dialog to an NPC, you first need to find their character description ID.

For example, in the following code extract, the character description ID is `stalker_western_goods_trader`.

> **File :** `gamedata/configs/gameplay/character_desc_western_goods_npcs.xml`
> ```XML
> <xml>
>     <specific_character id="stalker_western_goods_trader" team_default="1">
>         ...
>     </specific_character>
> </xml>
> ```

> **Info:**  
> Character descriptions are found in `gamedata/configs/gameplay/`.


## Defining new named locations

In order to guide the player, the game must know where the player should even end-up. To that end, you must define a new named location.

- First, go to the location where you would like the player to be teleported to. Stand and look where you want the player to be placed and oriented.
- Once you're satisfied with the placement, open the debug menu (`F7`) and in the `Execute Action` group, use `Record position`.
- This will save a lot of information about your location to a file called `positional_info.txt`, in your game installation folder. Find and open that file.
- Copy the position, the direction, the game vertex id, and the level vertex id to a new DLTX file, similarly to the following example.

> **File :** `gamedata/configs/mod_named_locations_my_mod.ltx`
> ```ini
> [my_named_location_guide_dest_some_level]
> position                          = -72.8004 ,-6.9772 ,57.4624, 67, 2455
> orientation                       = 0.0 ,-1.5 ,0.0
> ```

> **Important :**  
> The name `my_named_location_guide_dest_some_level` is indicative, and should obviously be changed. A good naming convention is `<your_mod_name>_guide_dest_<level_name>_<area_name>`. For example, for the Railway Bridge in Cordon, you would name it `my_mod_guide_dest_cordon_railway_bridge`.

## Assigning a route to a guide

Now that you have both the character description ID, and the named location, you can use both to make an NPC offer a route to that location.

For this, create a file with a name like `guides_*.ltx` (where `*` is a unique name of your choosing) in `gamedata/configs/plugins/western_goods/guides/`.

> **File :** `gamedata/configs/plugins/western_goods/guides/guides_my_mod.ltx`
> ```ini
> @[character_description_id]
> my_named_location_guide_dest_some_level = 10000
> ```

> **Important :**  
> Again, `guides_my_mod.ltx`, `character_description_id` and `my_named_location_guide_dest_some_level` are all placeholders. You should use what you have learned in this guide.

> **Info:**  
> You can change the number `10000` to any value you want. This is the price the player will have to pay for the route. If you set it to `0`, the dialog will display `Free`.

And that is it ! With all this, the NPC you chose should have a line of dialog, that offers to guide to the player to the location for the given price.
