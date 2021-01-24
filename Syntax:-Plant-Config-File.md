A plant configuration file is composed of the following subsections inside a YAML file:
1. Plant Item (REQUIRED)
2. Plant Goods (OPTIONAL)
3. Recipes (OPTIONAL)
4. Growing (OPTIONAL)

Plant Item Id of item created by a plant config file is the filename of the plant config. E.g. plant item created by file named corn.yml would have the id of 'corn'.

# Plant Config Syntax

TODO: write stuff here on the sections mentioned above

# Subsection Syntax

## Value Types

Plant configs have fields that may support either only YAML values or both YAML values and PlantScript blocks of certain Script Types.

### YAML Values
* **int** -> Denoted by numbers that don't contain a decimal place and are not surrounded by quotes.
  * Examples: 0, -20, 5023
* **double** -> Denoted by numbers that contain a decimal place and are not surrounded by quotes.
  * Examples: 1.0, -20.5, 5023.4532
* **string** -> Denoted by any sequence of characters on a line that may or may not be surrounded by quotes. If a parameter is of type **string**, then a sequence of numbers will also be read as a **string**.
  * Examples: hello, 'hello', "hello123", 12345
* **boolean** -> Denoted by writing **true** or **false**. Only strings 'true' and 'false' in parameters of type boolean will be transformed into their corresponding **boolean** values.
  * Examples: true, false, 'true', 'false', "true", "false"

### Script Types
* **LONG** -> Denoted by any YAML **int** or any PlantScript block of type **LONG**.
* **DOUBLE** -> Denoted by any YAML **double** or any PlantScript block of type **DOUBLE**.
* **STRING** -> Denoted by any YAML **string** or any PlantScript block of type **STRING**.
* **BOOLEAN** -> Denoted by any YAML **boolean** or any PlantScript block of type **BOOLEAN**.
* **SCRIPT** -> Supports use of any PlantScript block of any type.

## Item Section

An Item Section can contain the following fields:
* **material** -> **(string, optional)** Defines appearance of item by [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) enum. If set to PLAYER_HEAD or PLAYER_WALL_HEAD, skull-texture field is applied. Not used if link field is set.
* **skull-texture** -> **(string, optional)** Encoded texture url to apply to PLAYER_HEAD or PLAYER_WALL_HEAD. Only used if material is set to those values.
* **link** -> **(string, optional)** Links to plant item/good/seed defined in any present plant config. Item sections that create a plant item cannot contain a link to avoid circular references.
* **display-name** -> **(string, optional but recommended)** Display name of item. Supports formatting codes with the '&' symbol. By default, the display name will be colored light purple.
* **amount** -> **(int > 0, default: 1)** Amount of item in item stack.
* **lore** -> **(list of strings, optional)** Lore to display alongside item. Supports formatting codes with the '&' symbol.
* **buy-price** -> **(double/int, optional)** Price to buy item. Only relevant if Vault plugin is present.
* **sell-price** -> **(double/int, optional)** Price to sell item. Only relevant if Vault plugin is present.
* **damage** -> **(int, optional)** Damage to apply to an item (0 is no damage). Only applicable to damageable item types.
* **unbreakable** -> **(true/false, optional)** Sets whether item is breakable. Only applicable to damageable item types.
* **custom-model-data** -> **(int, optional)** Sets CustomModelData property of item. As of version 1.15, cannot be longer than 7 digits and cannot start with 0.
* **flags** -> **(list of strings, optional)** Item Flags to apply to an item by [ItemFlag](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html) enum. Include only one flag per list item.
* **enchantments** -> **(list of strings, optional)** Enchantments to apply to item by [Enchantment](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) enum. Syntax is "enchantment:level", starting at 1 for Level 1.
* **potion-effects** -> **(list of strings, optional)** Potion effects to apply to item by [PotionEffectType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html) enum. Only applied if material is of type Potion. Syntax is "potionEffectType:duration:amplifier", or "potionEffectType:duration" if amplifier is assumed to be 0. Amplifier value of 0 is the default level of potion effect and lags behind the number in the name by 1. E.g. amplifier value 1 produces a level 2 potion effect.
* **potion-data** -> **(subsection, optional)** Base potion, only applied if material is of type Potion.
  * **type** -> **(string, required)** Base potion defined by [PotionType](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionType.html) enum.
  * **extended** -> **(true/false, default: false)** Sets whether potion is extended; as if added redstone to base potion.
  * **upgraded** -> **(true/false, default: false)** Sets whether potion is upgraded; as if added glowstone to base potion.
* **potion-color** -> **(subsection, optional)** Color for potion, only applied if material is of type Potion. Expects r/g/b values between 0 and 255.
  * **r** -> **(int, 0-255)**
  * **g** -> **(int, 0-255)**
  * **b** -> **(int, 0-255)**
* **consumable** -> **([Consumable Section](https://github.com/Kosinkadink/PerformantPlants/wiki/Plant-Config-File-Syntax#consumable-section), optional)** Defines consumable behavior for item; only applicable to item sections that define plant items.

Item Section Fields Raw:
```
material: <Material> # (string, ignored if link set)
skull-texture: <Encoded Texture String> # (string, only relevant if material is PLAYER_HEAD or PLAYER_WALL_HEAD) 
link: <plant id> # (string, optional)
display-name: <name> # (string, optional but recommended)
amount: <amount> # (int, default: 1)
lore: # (list of strings, optional)
  - 'list of lore strings'
buy-price: <price> # (double/int, optional)
sell-price: <price> # (double/int, optional)
damage: <damage amount> # (int, optional)
unbreakable: <true/false> * (boolean, optional)
custom-model-data: <data> (int, optional)
flags: # (list of strings, optional)
  - '<item flag>' # (e.g. -> 'HIDE_ENCHANTS')
enchantments: # (list of strings, optional)
  - '<enchantment:level>' # (e.g. -> 'sharpness:5')
potion-effects: # (list of strings, optional)
  - '<potionEffectType:duration:amplifier>' # (e.g. -> 'regeneration:200:1)
  - '<potionEffectType:duration> # (assumes amplifier is 0)
potion-data: # (base potion, string, optional)
  type: <potion type> # (string, required)
  extended: <true/false> # (extended duration, boolean, optional)
  upgraded: <true/false> # (upgraded effect, boolean, optional)
potion-color: # (optional)
  r: <0-255> # (int)
  g: <0-255> # (int)
  b: <0-255> # (int)

```

## Required Item Section

A Required Item Section can contain the following fields:
* **item** -> **([Item Section](https://github.com/Kosinkadink/PerformantPlants/wiki/Plant-Config-File-Syntax/#item-section), required)** Item that is required; can include link to a plant item.
* **take-item** -> **(true/false, default: false)** Whether the required item should be taken/decremented
* **in-hand** -> **(true/false, default: false)** Whether the required item should be in hand (either main or offhand) to count
* **add-damage** -> **(int > 0, default: 0)** Damage to be added to required item. Only affects damageable items. 

Required Item Section Fields Raw:
```
item: # (Item Section, link allowed, required)
take-item: <true/false> (boolean, default: false)
in-hand: <true/false> (boolean, default: false)
add-damage: <damage amount> (int > 0, default: 0)
```

## Consumable Section

A Consumable Section is a map of different consumption effects based on items held in hands/inventory. Due to limitations of the built-in YAML configuration access point in Spigot, the list of consumables has to be provided as different entries in a map; see the Consumable Section Fields Example.

Consumable Section Fields Raw:
```
consumable:
  0:
    required-items: (map of Required Item Section, optional, defaults to no required items)
      0: # (Required Item Section)
    take-item: <true/false> (boolean, default: true)
    missing-food: <true/false> (boolean, default: false)
    normal-eat: <true/false> (boolean, default: true)
    add-damage: <damage amount> (int > 0, default: 0)
    give-items: (map of Item Section, optional)
      0: # (Item Section)
    effects: (map of Effects, optional)
      0: # (Effect Section)   
```

# Effect Syntax

TODO: write stuff about syntax for each effect type

# Recipe Syntax

TODO: write stuff about syntax for each recipe type
