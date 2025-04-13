Compared to the base kit of the modpacks, there have been some configurations and balancing done by default. 

*"This is my design"*

***
 
### [Ars Nouveau](https://www.curseforge.com/minecraft/mc-mods/ars-nouveau)

Requires more Mana in for Drygmy Production to encourage a mix of Ars and Create. There are a lot of other ways to automate infinite drops.
```diff
- Drygmy production cost increased from 1k to 2k
```

Mana reworked to regen slower, but have a higher mana cap.
```diff
- Base Mana Regen reduced by 20% from 5 to 4
= Mana Update Interval reduced to match Regen from 5 to 4
- Mana Regen by Book Tier reduced by 20% from 1 to 0.8
- Mana Regen Enchantment reduced by 20% per level from 2 to 1.6
- Glyph Mana Regen reduced by ~10% from 0.33 to 0.3
- Potion Mana Regen reduced by 10% from 10 to 9
+ Base Max Mana increased by 20% from 100 to 120
+ Max Mana per Glyph increased by 20% from 15 to 18
+ Max Mana per Book Tier increased by 20% from 50 to 60
+ Mana Boost increased by 20% per level from 25 to 30
```


### [Corail Tombstone](https://www.curseforge.com/minecraft/mc-mods/corail-tombstone)

```diff
Server Configs
+ Increased duration of ghost form from 2 minutes to 10 minutes
 
Client Configs
+ priorize_tool_on_hotbar = true
- font_rule = "VANILLA"
```

### [EMI](https://modrinth.com/mod/emi)

```diff
= Configured for maximum information
+ Moved slightly to prevent blocking curios
```

[FallingTree](https://modrinth.com/mod/fallingtree)
```diff
+ breakMode": "FALL_ITEM"
- speedMultiplicand: 1.0
```

### [Mods Optimizer](https://modrinth.com/mod/mods-optimizer)

```diff
+ Added `keymap` as client side
```

### [Item Obliterator](https://modrinth.com/mod/item-obliterator)
```diff
- Obliterated Supplementaries' Quiver
```
### [ParCool!](https://modrinth.com/mod/parcool)

  Limitations have been enforced, and slightly tweaked to be higher such that it can keep up with Create and Ars once they get going.

```diff
+ Limitations Enforced = true
- allow_infinite_stamina = false
- allow_disabling_wall_jump_cooldown = false
+ Max Roll Speed from 1.0 to 2.0
+ Max Sprint Speed from 2.0 to 4.0
+ Max Swim Speed from 2.0 to 4.0
= Fast run also replaces Sprint.
``` 

### [Shield Expansion](https://modrinth.com/mod/shield-expansion)

```diff
+ No more cooldown from lowering shield
```

### [Starter Kit](https://modrinth.com/mod/starter-kit)

```diff
+ Start with a full set of Leather Armor, Shield and Stone Tools.
+ Start with a Copper Backpack with Feeding Upgrade
+ Start with various sushis.
+ Start with 10 minutes of Nightvision, Energized, Speed and Shielding
```


### [Stylish Effects](https://modrinth.com/mod/stylish-effects)

```diff
+ Moved Effects to prevent blocking Curios and EMI
```

### [Xaero's Minimap](https://modrinth.com/mod/xaeros-minimap)
```diff
= Changed the colour coding on the Entity Radar
= List Players will also expand the minimap.
= Lots of Information displayed
```
