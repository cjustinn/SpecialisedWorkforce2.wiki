# What are attributes?
Attributes are modifiers for different gameplay mechanics which are associated with professions. They have optional Vault-based economy integration, allowing you to reward players with in-game currency for engaging with their chosen profession, and can have gameplay impacts ranging from increasing drop yields from blocks or mobs, to providing experience for completing certain crafting recipes.

# Available Attributes
The following attributes are currently available in the plugin, as of the latest version. All attributes support the `levelThreshold` property to prevent the attribute from activating until the user has reached the specified profession level. Additionally, the `paymentModifier` and `experienceModifier` properties are supported by all attributes and will affect the amount of profession experience and economic rewards (if enabled) the player will receive. When you reach a new level, if new attributes are unlocked you can optionally display details about an attribute - as such, all attributes accept the `title` and `unlockMessage` properties.
## BONUS_BLOCK_DROPS
### Description
The BONUS_BLOCK_DROPS attribute allows you to provide players with increases to the drop yields from broken blocks. The blocks affected can be whitelisted using the `targets` field when defining the attribute, and the number of drops and the chance that they'll trigger can be modified using the `chance` and `amount` modifiers.
### Definition Format
```YAML
attributeId:
  targets:
  - DIRT
  - GRASS_BLOCK
  - etc.
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: BONUS_BLOCK_DROPS
```

## BONUS_MOB_DROPS
### Description
The BONUS_MOB_DROPS attribute allows you to provide players with increases to the drop yields from killed mobs. The mobs affected are whitelisted using the `targets` property in the attribute definition, and the number of extra items and the chance that the attribute activates can be modified using the `chance` and `amount` modifiers.
### Definition Format
```YAML
attributeId:
  targets:
  - ZOMBIE
  - SKELETON
  - CREEPER
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: BONUS_MOB_DROPS
```

## BONUS_ARCHAEOLOGY_DROPS
### Description
With the BONUS_ARCHAEOLOGY_DROPS attribute you can provide players with a chance to receive extra drops from using a brush on suspicious sand/gravel. You can use the `amount` and `chance` properties in the attribute definition to control how many extra drops the player will receive, as well as how likely the attribute is to activate. You can use the `targets` attribute to have the attribute only provide extra drops of certain item types (such as armor trims).
### Definition Format
```YAML
attributeId:
  targets:
  - WILD_ARMOR_TRIM_SMITHING_TEMPLATE
  - SILENCE_ARMOR_TRIM_SMITHING_TEMPLATE
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: BONUS_ARCHAEOLOGY_DROPS
```

## BONUS_HONEY_DROPS
### Description
The BONUS_HONEY_DROPS attribute allows you to provide players with increased drops from harvesting honey from a beehive or nest. It accepts the `chance` and `amount` properties to control the activation chance and the amount of extra drops to provide, as well as the `targets` property where you can specify which type of hive/nest resources should be impacted; this can include HONEYCOMB and HONEY_BOTTLE.
### Definition Format
### Definition Format
```YAML
attributeId:
  targets:
  - HONEYCOMB
  - HONEY_BOTTLE
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: BONUS_HONEY_DROPS
```

## BONUS_FISHING_DROPS
### Description
The BONUS_FISHING_DROPS attribute provides a way for you to give players bonus drops whilst fishing. You can use the `targets` property to specify which fishing drops should be affected, as well as the `chance` and `amount` properties to control how likely the attribute is to activate and how many extra drops to provide when it does activate.
### Definition Format
```YAML
attributeId:
  targets:
  - RAW_SALMON
  - RAW_COD
  - ENCHANTED_BOOK
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: BONUS_FISHING_DROPS
```

## ANIMAL_BREED_BONUS
### Description
This attribute allows you to provide players with the chance to have breeding interactions to yield more than one offspring. The chance of this attribute activating is controlled using the `chance` property, the `amount` property determines the number of **extra** offspring to spawn when the breeding is successful (rounded **up**), and the `targets` property allows you to specify which animals should be affected by this attribute.
### Definition Format
```YAML
attributeId:
  targets:
  - COW
  - PIG
  - SHEEP
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: ANIMAL_BREED_BONUS
```

## ANIMAL_BREED_EXPERIENCE
### Description
This attribute allows you to reward players for breeding animals. The animal types which will provide increased experience from breeding are whitelisted using the `targets` property, and you can specify the amount of extra experience to provide with the `amount` property. The probability of the attribute activating is defined using the `chance` property.
### Definition Format
```YAML
attributeId:
  targets:
  - SHEEP
  - COW
  - CHICKEN
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: ANIMAL_BREED_EXPERIENCE
```

## CRAFTING_EXPERIENCE
### Description
This attribute allows you to provide players with minecraft experience for crafting certain items. The items which reward experience are whitelisted with the `targets` property, and the `amount` and `chance` properties specify the amount of experience to provide the player and the activation chance for the attribute.
### Definition Format
```YAML
attributeId:
  targets:
  - OAK_STAIRS
  - OAK_SLAB
  - OAK_FENCE
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: CRAFTING_EXPERIENCE
```

## FISHING_EXPERIENCE
### Description
With this attribute you can provide players with additional minecraft experience for successfully fishing. You can specify the `amount` property to define how much extra experience the player should receive, and the `chance` property to define the likelihood of the attribute activating.
### Definition Format
```YAML
attributeId:
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: FISHING_EXPERIENCE
```

## STONECUTTER_EXPERIENCE
### Description
This attribute lets you provide players with experience for using a stonecutter to craft any items specified in the `targets` property. You can use the `chance` and `amount` properties to define the equations used to determine the odds of the attribute activating, and the amount of experience to be given to the player when it does activate.
### Definition Format
```YAML
attributeId:
  targets:
  - STONE_STAIRS
  - STONE_SLAB
  - GRANITE_SLAB
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: STONECUTTER_EXPERIENCE
```

## SMELTING_EXPERIENCE
### Description
This attribute allows you to reward players with (extra) experience when they create a targeted item in a smoker, blast furnace, or furnace, with items whitelisted in the `targets` property. The chance of activation and amount of experience to add is defined as an equation in the `chance` and `amount` properties.
### Definition Format
```YAML
attributeId:
  targets:
  - IRON_INGOT
  - GOLD_INGOT
  - COOKED_BEEF
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: SMELTING_EXPERIENCE
```

## SMITHING_EXPERIENCE
### Description
This attribute allows you to provide players with experience when they use a smithing table to combine an item with a template. You can define which items should be targeted using the `targets` property - the *template slot* will be checked for matching items. Using the `chance` and `amount` properties, you can define how much experience should be granted and how likely the attribute is to activate.
### Definition Format
```YAML
attributeId:
  targets:
  - '{*}_smithing_template'
  - etc...
  chance: 0.1 + ({level} * 0.013)
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: SMITHING_EXPERIENCE
```

## REDUCE_ANVIL_COST
### Description
This attribute allows you to reduce the experience cost of combining items in an anvil. You can use the `amount` property to define the equation used to determine how many levels/experience should be taken off of the final combination cost. Amount should equate to a number between 0.0 and 1.0, inclusive. The resource and experience cost of completing the anvil interaction will be reduced by the result as a percentage - 0.7 would resolve to a 70% decrease in cost. You can also specify specific recipes which will be affected, as a whitelist, with the `targets` property. This attribute is guaranteed to activate.
### Definition Format
```YAML
attributeId:
  targets:
  - '{*}'
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: REDUCE_ANVIL_COST
```

## INCREASE_POTION_DURATION
### Description
Using this attribute allows you to increase the duration of player-brewed potions, scaling with profession level. You can define the duration increase amount as an equation in the `amount` property.
### Definition Format
```YAML
attributeId:
  amount: 1 * (1 + ({level} * 0.06))
  levelThreshold: 0
  type: INCREASE_POTION_DURATION
```

## DURABILITY_SAVE
### Description
The DURABILITY_SAVE attribute allows players to have a chance to negate damage to any tools of the specified types. Tools affected are whitelisted with the _targets_ property in the attribute definition, and the chance of the attribute activating can be configured to scale with level using the _chance_ property. This attribute rewards **25%** of regular profession experience when activated, and provides no economy rewards.
### Definition Format
```YAML
attributeId:
  targets:
  - '{*}_PICKAXE' # Using the {*} wildcard means that any tools ending with '_PICKAXE' will be targeted.
  - '{*}_SHOVEL'
  - etc.
  chance: 0.1 + ({level} * 0.013)
  levelThreshold: 10
  type: DURABILITY_SAVE
```