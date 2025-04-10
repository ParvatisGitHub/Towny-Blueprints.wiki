# Resource Templates
With resource templates you can have an upkeep or income for a blueprint giving/taking a random selection of resources or giving/taking multiple resources
All resource templates should be specified in the blueprint file and their corresponding yml should be located in the resource_templates folder in your plugin directory
### Example Blueprint Use
As you can see in the example blueprint, using a template income or upkeep works similarly, you just need to put `template:` before the name of the resource template from your resource_templates folder to use

    # Tier 2 Mine Blueprint
    name: "Industrial Diamond Mine"
    description: "An medium mine for resource gathering"
    display_material: DIAMOND_ORE
    type: "mine"
    size:
      x: 8
      y: 8
      z: 8
    required_blocks:
      LOGS: 20
      WOODEN_STAIRS: 6
      WOODEN_FENCES: 5
      RAIL: 3
      DIAMOND_ORE: 6
    daily_income: 32
    income_type: "template:mine_diamond_tier2"
    upkeep_type: "template:quarry_upkeep_t2"
    placement_cost: 1000
    permission_node: "townyblueprints.blueprint.mine.2"
    max_per_town: 1
    required_town_level: 1
    upgrades_to: "mine_diamond_tier3"
    upgrade_cost: 2000
### Example Resource Template
As you can see below, resource templates work similarly to the upkeep/income settings, but you have the option of specifying a max and min amount to give a random value or setting them both the same to give a consistent value and you have a random selection toggle so it either would randomly pull which resource type to give/take with a weighted option to set the odds or give/take them all.

    # Farm Upkeep Template
    name: "Farm Upkeep"
    description: "Upkeep template for farms requiring both tools and money"
    random_selection: false # We want all resources to be required
    
    resources:
      tool:
        type: "TOOL"
        tool_type: "HOE"
        durability_drain: 10
        weight: 1.0
      money:
        type: "MONEY"
        min_amount: 10
        max_amount: 10
        weight: 1.0
      item:
        type: "vanilla:WHEAT"
        min_amount: 10
        max_amount: 10
        weight: 1.0
