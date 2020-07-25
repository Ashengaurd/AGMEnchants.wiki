# config.yml
## Prefix
This prefix is used on plugin messaging.  
> Note: Color code is `§`(Alt + 21) in this section.
## Check
with enabling these checks, the plugin will auto check and warn when an operator joins the server.  
Since plugin checks for any enchantment which is not installed, there is a blacklist for enchantments you don't want to install.  
By adding any enchantment to this list, The plugin ignores that and you won't receive any reminder for new enchantment for that plugin
## Debug
This is only for developing purposes, But you can use it to debug your problem and help support.
### Enable
Enables the debug mode
### Other levels
If `Enable: true` then all levels that set to `true` will be active and send debug messages
## InGameMessages
This will enable or disable in-game console messages
### Info
Allows plugin **Info** messages in-game.  
> Note: You need `AGMEnchants.Messages.Info` to receive messages.
### Warning
Allows plugin **Warning** messages in-game.  
> Note: You need `AGMEnchants.Messages.Warning` to receive messages.
### Debug
Allows plugin **Debug** messages in-game.  
> Note: You need `AGMEnchants.Messages.Debug` to receive messages.
## ItemsList
This section will group items to use them in enchantments config files.
# Default Config
```YAML######################################################################
#   ______    _________________________     ______          ______   #
#  |      \   \                        |   |      \        /      |  #
#  |       \   \    ___________________|   |       \      /       |  #
#  |   |\   \   \   \                      |   |\   \    /   /|   |  #
#  |   | \   \   \   \                     |   | \   \  /   / |   |  #
#  |   |__\   \   \   \     ___________    |   |  \   \/   /  |   |  #
#  |           \   \   \    \          |   |   |   \      /   |   |  #
#  |    ____    \   \   \    \_____    |   |   |    \____/    |   |  #
#  |   |    \    \   \   \         |   |   |   |              |   |  #
#  |   |     \    \   \   \________|   |   |   |              |   |  #
#  |   |      \    \   \               |   |   |              |   |  #
#  |___|       \____\   \______________|   |___|              |___|  #
#                                                                    #
######################################################################
#  AGM Ranks                                                         #
#  Website: https://agmdev.xyz/                                      #
#  Discord: https://agmdev.xyz/discord                               #
#  Wiki: https://github.com/Ashengaurd/AGMEnchants/wiki              #
######################################################################

Prefix: AGMEnchants

Check:
  Enchantments: true
  Updates: true

  BlacklistedEnchantments: []

Debug:
  Enable: false
  General: true
  Enchants: true
  GUI: true
  PlaceholderAPI: true

InGameMessages:
  Info: true
  Debug: true
  Warning: true

ItemsList:
  SWORDS:
    - NETHERITE_SWORD
    - DIAMOND_SWORD
    - IRON_SWORD
    - GOLD_SWORD
    - STONE_SWORD
    - WOODEN_SWORD
  AXES:
    - NETHERITE_AXE
    - DIAMOND_AXE
    - IRON_AXE
    - GOLD_AXE
    - STONE_AXE
    - WOODEN_AXE
  PICKAXES:
    - NETHERITE_PICKAXE
    - DIAMOND_PICKAXE
    - IRON_PICKAXE
    - GOLD_PICKAXE
    - STONE_PICKAXE
    - WOODEN_PICKAXE
  SHOVELS:
    - NETHERITE_SHOVEL
    - DIAMOND_SHOVEL
    - IRON_SHOVEL
    - GOLD_SHOVEL
    - STONE_SHOVEL
    - WOODEN_SHOVEL
  ARMORES:
    - NETHERITE_HELMET
    - NETHERITE_CHESTPLATE
    - NETHERITE_LEGGINGS
    - NETHERITE_BOOTS
    - DIAMOND_HELMET
    - DIAMOND_CHESTPLATE
    - DIAMOND_LEGGINGS
    - DIAMOND_BOOTS
    - IRON_HELMET
    - IRON_CHESTPLATE
    - IRON_LEGGINGS
    - IRON_BOOTS
    - CHAINMAIL_HELMET
    - CHAINMAIL_CHESTPLATE
    - CHAINMAIL_LEGGINGS
    - CHAINMAIL_BOOTS
    - GOLD_HELMET
    - GOLD_CHESTPLATE
    - GOLD_LEGGINGS
    - GOLD_BOOTS
    - LEATHER_HELMET
    - LEATHER_CHESTPLATE
    - LEATHER_LEGGINGS
    - LEATHER_BOOTS
  CHESTPLATES:
    - NETHERITE_CHESTPLATE
    - DIAMOND_CHESTPLATE
    - IRON_CHESTPLATE
    - CHAINMAIL_CHESTPLATE
    - GOLD_CHESTPLATE
    - LEATHER_CHESTPLATE
  BOOTS:
    - NETHERITE_BOOTS
    - DIAMOND_BOOTS
    - IRON_BOOTS
    - CHAINMAIL_BOOTS
    - GOLD_BOOTS
    - LEATHER_BOOTS
  LEGGINGS:
    - NETHERITE_LEGGINGS
    - DIAMOND_LEGGINGS
    - IRON_LEGGINGS
    - CHAINMAIL_LEGGINGS
    - GOLD_LEGGINGS
    - LEATHER_LEGGINGS
  HELMET:
    - NETHERITE_HELMET
    - DIAMOND_HELMET
    - IRON_HELMET
    - CHAINMAIL_HELMET
    - GOLD_HELMET
    - LEATHER_HELMET
```