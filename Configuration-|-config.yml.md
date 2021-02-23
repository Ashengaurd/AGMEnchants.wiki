You can find the default file [here](https://github.com/Ashengaurd/AGMRanks/blob/master/config.yml). It's also recommended to read [this page](https://github.com/Ashengaurd/AGMCore/wiki/General-Config).  
There are other sections that are explained here.
```YAML
Check:
  PluginUpdates: true
  
  # Will ignore these in update check.
  BlacklistedEnchants: []
  BlacklistedRunes: []

# This plugin uses the item lore to show all enchantments and the rune.
LoreConfig:
  # Show them above the custom item lore
  AboveItemLore: true
  # Explain each one like the Hypixel's skyblock
  ShowLore: true
  # A line to separate normal lore section and this section
  SeparatorLine: '§f------------------------------'
  # If the number of enchantments passes the value defined it will compress and show them in one line.
  Compress: false
  CompressLimit: 8

# Change the color these are shown in the lore.
Colors:
  Enchants:
    Normal: '§7'
    Cursed: '§c'
    Treasure: '§b'
  Runes:
    Common: '§7'
    Uncommon: '§a'
    Rare: '§b'
    Epic: '§d'
    Legendary: '§6'

# A list of materials list to simplify the applicable section in enchantments and runes config
ItemsList:
  ...
```

