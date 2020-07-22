# config.yml
## Prefix
This prefix is used on plugin messaging.  
> Note: Color code is `§`(Alt + 21) in this section.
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
```YAML
######################################################################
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
```