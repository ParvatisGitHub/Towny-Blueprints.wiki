# Blueprint Neccessary Settings
Blueprints need a name, a size, an income, an upkeep, a placement cost, and a permission node.
Generally you will set the permission node to be the same as the name, for instance if you set `name: Big Warehouse` you would also have `permission_node: "townyblueprints.blueprint.bigwarehouse"`

Additionally you should set a size for the blueprint as if you don't it will default to a 1x1x1 area which isn't ideal for most uses.

Placement cost will always be the cost in whatever currency your server uses to place down the blueprint, this can be set to 0, but it must be set to something

For size just set the dimensions to whatever works best for your blueprint, for simplicity I tend to stick with a square area

For upkeep and income settings see further down under the `Income and Upkeep Settings` section

For required blocks, mobs, biomes, see [`Required Settings`](https://github.com/ParvatisGitHub/Towny-Blueprints/wiki/_new#required-settings)
    
    **EXAMPLE**
    name: "Example"
    size:
      x: 8
      y: 10
      z: 8
    townyblueprints.blueprint.example"
# Additional Settings
Some more settings you have for the blueprint are description, display_material, type, max per town, required town level, and load.

Description really is just a flavor text players see when they look at the blueprint in the list gui.

The display material setting lets you choose what in game block or item is show in the list gui.

The type setting lets you categorize blueprints for ease of handling. You can set per type restrictions in the config and even set per type icons to be shown on webmaps if enabled in the config.

Max per town and required town level are both pretty straight forward, all they do is limit either how many you can place in a town or requires your town to reach a minimum town level first before you can start placing this blueprint

Load is an optional setting but this can add a layer of complexity to blueprint management by forcing players to think about what kind of development path they want their town to focus on and planning out their expansion. Each town has a max load set by the config which goes up with town level, and each blueprint takes up a certain amount of that space. So that once youve placed enough blueprints you cant place down any more if you would exceed your town load.
    
    **EXAMPLE**
    description: "This is an example text"
    type: "Example"
    display_material: PAPER
    max_per_town: 5
    required_town_level: 2
    build_load: 15
# Required Settings
### Blocks
This setting is a list of required blocks and the required amounts.

The purpose of this is to give players creativity over how blueprints come to life in their town, so that while two towns may have the same blueprints they won't necessarily look identical. Utilizing this in addition to required schematics is useful as this setting still gives players complete freedom to build while required schematics imposes some limitation to reign in player abuse of the blueprint systems.

Required blocks also supports block definitions, so that you can open up building possibilities. For example, instead of requiring oak planks in a build you can specify planks instead to encompass all wooden plank types. You can add and edit these definitions in the block_definitions.yml file in the plugin folder.

    **EXAMPLE**
    required_blocks:
      BOOKSHELF: 16
      LECTERN: 2
      WOODEN_SLABS: 1
      GLASS: 2
      LOGS: 2
### Mobs
This setting is a list of required mobs detected in the blueprint area and the required amounts.

This setting is useful for creating farm blueprints that give production for mob resources, for example a sheep pen could give a wool upkeep, chickens could give eggs and so on.

    # Required mobs
    required_mobs:
      COW: 4
      SHEEP: 4
      CHICKEN: 6
### Biomes
This setting is a list of required biome the blueprint must be placed in, and forbidden biomes that the blueprint can never be placed in.

This setting is useful if you want to restrict a biome, for example farms maybe shouldnt work in snowy biomes or the desert.

This setting is also useful if you want a specific biome for your blueprint to work, for example maybe mines should only be allowed in mountainous areas, or tree farms in forests.

    # Required biomes - must be in at least one of these
    required_biomes:
      - DESERT
      - DESERT_HILLS
    
    # Forbidden biomes - cannot be in any of these
    forbidden_biomes:
      - OCEAN
      - DEEP_OCEAN
      - FROZEN_OCEAN
      - COLD_OCEAN
      - LUKEWARM_OCEAN
      - WARM_OCEAN

### Schematics
This setting is a list of required schematics from the plugins schematics folder, that must be present in the build for the blueprint to function.

The purpose of this is to give the option of requiring specific structures within the blueprint in order to get around the issue of players block vomiting in order to have a "functional" build. Required blocks is still useful as using that setting gives players freedom to build how they want while this setting imposes some limitations to reign in abuse of the system


    # Required schematic - must match exactly without .schem
    required_schematic: "mine_entrance"

# Income and Upkeep Settings
## Income Settings
You have a few income settings to choose from. You can give money, items, territory bonus blocks, or you can specify a resource template to pull from, see Resource Templates.
### Money
This setting allows income to give money to the town bank

    **EXAMPLE**
    #MONEY SETTINGS
    daily_income: 64
    income_type: "MONEY"
### Items
This setting allows income to give a specified number of specific items to your warehouse chests.
Towny-Blueprints supports custom items from other plugins as well, you don't need to specify vanilla: before the item if it is a vanilla item, however, to give custom items you would need to specify the customItemPlugin: before the item. for example,
    
    income_type: "vanilla:IRON_SWORD"   
    income_type: "mythicmobs:LEGENDARY_SWORD"
    income_type: "itemsadder:gems:ruby"
    income_type: "mmoitems:STAFF:APPRENTICE_STAFF"
    income_type: "oraxen:mystic_pickaxe"

Example Income settings for vanilla item:
   
    **EXAMPLE**
    #ITEM SETTINGS
    daily_income: 64
    income_type: "vanilla:WHEAT"
### Territory Bonus Blocks
This plugin also allows an active blueprint to give the town a territory bonus. You only need to set the income type to bonus and then specify the bonus town blocks it will give.

    **EXAMPLE**
    income_type: "BONUS"
    bonus_town_blocks: 10
## Upkeep Settings
You have a few upkeep settings to choose from. You can take money, items, tool durability, or you can specify a resource template to pull from, see Resource Templates. You can also give a bonus or penalty for having multiples of the same blueprint through the grouped upkeep settings

### Money Settings
This setting allows upkeep to pull money from the town bank

    **EXAMPLE**
    #MONEY SETTINGS
    daily_upkeep: 64
    upkeep_type: "MONEY"
### Item Settings
This setting allows upkeep to pull a required amount of specific items from your warehouse chests.
Towny-Blueprints supports custom items from other plugins as well, you don't need to specify vanilla: before the item if it is a vanilla item, however to pull custom items you would need to specify the customItemPlugin: before the item. for example
    
    upkeep_type: "vanilla:IRON_SWORD"   
    upkeep_type: "mythicmobs:LEGENDARY_SWORD"
    upkeep_type: "itemsadder:gems:ruby"
    upkeep_type: "mmoitems:STAFF:APPRENTICE_STAFF"
    upkeep_type: "oraxen:mystic_pickaxe"

Example Upkeep settings for vanilla item:
   
    **EXAMPLE**
    #ITEM SETTINGS
    daily_upkeep: 64
    upkeep_type: "vanilla:WHEAT"
### Tool Settings
The tool type can also pull from the tool_definitions.yml so in addition to being able to specify for example that it would pull durability from an iron_axe you can instead specify Axe to drain durability from any axe detected in the warehouse.

    **EXAMPLE**
    #Tool upkeep settings
    upkeep_type: "TOOL"
    tool_type: "AXE"
    durability_drain: 10
### Grouped Upkeep Settings
Grouped upkeep allows you to share upkeep cost among multiple of the same blueprints and gives you an upkeep multiplier if you have enough blueprints placed. This can be used to both incentivise multiple of the same blueprint or discourage it. 

For example: if you want mines to be really costly to maintain you could set the required count to 3, disabled shared upkeep, and give it an upkeep multiplier of 1.8 which would almost double a towns upkeep requirement if they wanted to keep building mines.

Conversely, if you want lumberyards to be cheaper to maintain, you could set the required count to 3, enable shared upkeep, and give it an upkeep multiplier of 0.7 which would give the town a 30% cost reduction for having this blueprint type and share the upkeep of one lumberyard to cover all of them.

    **EXAMPLE**
    # Grouped upkeep settings
    required_count: 2
    shared_upkeep: true
    upkeep_multiplier: 0.8
# Example Blueprints
Town Hall
    
    # Town Hall Blueprint
    name: "Town Hall"
    description: "The Town Center"
    display_material: LECTERN
    type: "government"
    size:
      x: 8
      y: 16
      z: 8
    required_blocks:
      BOOKSHELF: 16
      LECTERN: 2
      CRAFTING_TABLE: 1
      CHEST: 2
      BARREL: 2
    daily_income: 10
    income_type: "BONUS"
    upkeep_type: "MONEY"
    daily_upkeep: 100
    placement_cost: 5000
    permission_node: "townyblueprints.blueprint.hall"
    bonus_town_blocks: 10


Potato Farm

    # Farm Blueprint
    name: "Potato Farm"
    description: "A Simple Potatofarm"
    display_material: POTATO
    type: "farm"
    size:
      x: 7
      y: 4
      z: 7
    required_blocks:
      FARMLAND: 28
      WATER: 1
      POTATOES: 28
    # Required biomes - must be in at least one of these
    required_biomes:
      - PLAINS

    # Forbidden biomes - cannot be in any of these
    forbidden_biomes:
      - OCEAN
      - DEEP_OCEAN
      - FROZEN_OCEAN
      - COLD_OCEAN
      - LUKEWARM_OCEAN
      - WARM_OCEAN
    daily_income: 64
    income_type: "vanilla:POTATO"
    upkeep_type: "TOOL"
    tool_type: "HOE"
    durability_drain: 10
    placement_cost: 500
    permission_node: "townyblueprints.blueprint.farm"
    required_town_level: 1
    max_per_town: 10
    # Grouped upkeep settings
    required_count: 2
    shared_upkeep: true
    upkeep_multiplier: 0.8

Sawmill

    # Lumbermill Blueprint Example
    name: "Sawmill"
    description: "A sawmill that requires oak logs to operate"
    display_material: STONECUTTER
    type: "sawmill"
    size:
      x: 16
      y: 5
      z: 16
    required_blocks:
      LOGS: 32
      STONECUTTER: 7
      WOODEN_FENCES: 23
      RAIL: 10
    daily_income: 32
    income_type: "vanilla:OAK_PLANKS"
    upkeep_type: "vanilla:OAK_LOGS"
    daily_upkeep: 4
    placement_cost: 1000
    permission_node: "townyblueprints.blueprint.sawmill"
    max_per_town: 1
