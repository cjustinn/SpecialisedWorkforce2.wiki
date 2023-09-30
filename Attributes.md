# What are attributes?
Attributes are modifiers for different gameplay mechanics which are associated with professions. They have optional Vault-based economy integration, allowing you to reward players with in-game currency for engaging with their chosen profession, and can have gameplay impacts ranging from increasing drop yields from blocks or mobs, to providing experience for completing certain crafting recipes.

# Available Attributes
The following attributes are currently available in the plugin, as of the latest version. All attributes support the _levelThreshold_ property to prevent the attribute from activating until the user has reached the specified profession level.
## BONUS_BLOCK_DROPS
### Description
The BONUS_BLOCK_DROPS attribute allows you to provide players with increases to the drop yields from broken blocks. The blocks affected can be whitelisted using the _targets_ field when defining the attribute, and the number of drops and the chance that they'll trigger can be modified using the _chance_ and _amount_ modifiers.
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