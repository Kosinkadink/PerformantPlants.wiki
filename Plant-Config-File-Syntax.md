A plant configuration file is composed of the following subsections inside a YAML file:
1. Plant Item (REQUIRED)
2. Plant Goods (OPTIONAL)
3. Recipes (OPTIONAL)
4. Growing (OPTIONAL)

# Item Section

An Item Section can contain the following fields:
* Material -> Defines appearance of item by [Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) enum. If set to PLAYER_HEAD or PLAYER_WALL_HEAD, skull-texture field is applied.

## All Item Section Settings

Item Section Example:
```
material: <Material> (string, ignored if link set)
skull-texture: <Encoded Texture String> (string, only relevant if material is PLAYER_HEAD or PLAYER_WALL_HEAD) 
link: <plant id> (string, optional)
amount: <amount> (int, default: 1)
lore: (list of strings, optional)
  - 'list of lore strings'
buy-price: <price> (double/int, optional)
sell-price: <price> (double/int, optional)
enchantments: (list of strings, optional)
  - '<enchantment:level>' (e.g. -> 'sharpness:5')
potion-effects: (list of strings, optional)
  - '<potionEffectType:duration:amplifier>' (e.g. -> 'regeneration:200:1)
  - '<potionEffectType:duration> (assumes amplifier is 0)
potion-data: (base potion, string, optional)
  type: <potion type> (string, required)
  extended: <true/false> (extended duration, boolean, optional)
  upgraded: <true/false> (upgraded effect, boolean, optional)
potion-color: (optional)
  r: <0-255> (int)
  g: <0-255> (int)
  b: <0-255> (int)

```
Possible values for fields:
* Material

Full Example Plant Configuration File:
