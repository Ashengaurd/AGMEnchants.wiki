# GUI.yml
## Item Tree
This is a Item Tree which is used in GUI.yml
```YAML
Material:
  ID: <Text>                                # Player_Head / Custom_Head / A Material Name
  Value: <Text | Integer>                   # For Player_Head receive player name or can be set to self to get the player head
                                            # For Custom_Head receive texture value
                                            # For Materials if you use Legacy receive Material Data
Name: <Text>       (Default: "§r")          # Display name for item
Lore: <Text Array> (Default: Empty)         # Item lore - Each Text will be set as a new line
Glow: <true/false> (Default: False)         # IF item should glow or not
```
> Note: In some cases, some of them are not used in GUI.yml  
> Note: Name, Lore, and Glow has a default value, If they are not provided, Default will be used

# Default Config
> Note: This config will work for 1.13+  
> If you use a legacy version (1.12-), Plugin will detect it and will use the legacy version of config
```YAML
######################################################################
#  Ranks GUI                                                         #
#  Website: https://agmdev.xyz                                       #
#  Discord: https://agmdev.xyz/discord                               #
#  Wiki: https://github.com/Ashengaurd/AGMEnchants/wiki              #
######################################################################

GUI:
  Title: AGMRanks
  TopBorder:
    Material:
      ID: YELLOW_STAINED_GLASS_PANE
  BottomBorder:
    Material:
      ID: RED_STAINED_GLASS_PANE
  RightButton:
    Material:
      ID: Custom_Head
      Value: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNjVhODRlNjM5NGJhZjhiZDc5NWZlNzQ3ZWZjNTgyY2RlOTQxNGZjY2YyZjFjODYwOGYxYmUxOGMwZTA3OTEzOCJ9fX0=
    Name: '&e&lMove to right'
    Lore: []
  LeftButton:
    Material:
      ID: Custom_Head
      Value: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZGE1M2QwNDc5N2I0N2E2ODQ4NGQxMTEwMjVkOTQwYTM0ODg2YTBmYThkYzgwNmU3NDU3MDI0YTg3ZjFhYmQ1NiJ9fX0=
    Name: '&e&lMove to left'
    Lore: []
```