# GUI File
## AGM GUI Item Tree 
AGMPlugins use the same API which allows them to use the same GUI API. So this tutorial is also the same for all AGM Plugins. But have a look for any update in this tutorial.                                         
***
A GUI Item Tree is made of 4 parts; `Material`, `Name`, `Lore`, `Glow`.  

Material is made of `Value` and `ID`, ID can accept Material names or two enums called `Custom_Head` and `Player_Head`.  
If you are using a legacy version of Minecraft like 1.12.2, You should use legacy names and data (Data is given to Value), You can also use the new naming system in 1.13+ but the plugin will translate them to the old version using data as it gets enabled.  
                                           
An example of Material (1.13+)    
```YAML
Material:                                                            
  ID: RED_STAINED_GLASS_PANE
```                                        
Another Example of Material (Legacy versions)
```YAML
Material:                                                            
  ID: STAINED_GLASS_PANE                                            
  Value: 14  
```                                                         
  
If you set `ID` to `Custom_Head` you need to give a Skin Value to `Value`.                                                   
An Example of `Custom_Head` item
```yaml
Material:
  ID: Custom_Head                                                   
  Value: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7...Y2YmVhMWE5ZGUxOSJ9fX0=
```        
If you set ID to `Player_Head` you need to give the player name to `Value`. You can also use `self` for the player's head     
An Example of `Player_Head`
```yaml
Material:                                                            
  ID: Player_Head                                                   
  Value: self
```                                                       
Another Example  
```yaml
Material:                                                            
 ID: Player_Head                                                   
 Value: Ashenguard  
```                                               
  
`Name` supports Placeholders provided by PlaceholderAPI and Alt Color code `&`.  
`Lore` can be empty with `[]` or can have multiple lines. Same as `Name`, `Lore` supports Placeholders and Alt Color Code.                       
`Glow` is optional with a default value of `false`, You can set it to true for a glow effect on the item                                             
A Simple Example (Border style)
```yaml
Material:                                                            
 ID: RED_STAINED_GLASS_PANE                                        
Name: &r                                                             
Lore: []   
```                          
Another Example
```yaml
Material:                                                            
 ID: Player_Head                                                   
 Value: self                                                       
Name: &e%Player_name%'s Head                                         
Lore:                                                                
 - This is &aYOURS                                                 
 - You have &4%Vault_eco_balance%$    
```                               

# Default Config
> Note: This config is the default for 1.13+  
> If you use a legacy version (1.12-), Plugin will detect it and will use the legacy version of config
```YAML
######################################################################
#  Ranks GUI                                                         #
#  Website: https://agmdev.xyz                                       #
#  Discord: https://agmdev.xyz/discord                               #
#  Wiki: https://github.com/Ashengaurd/AGMEnchants/wiki              #
######################################################################

GUI:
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
  Return:
    Material:
      ID: Custom_Head
      Value: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvYzY1Y2IxODVjNjQxY2JlNzRlNzBiY2U2ZTZhMWVkOTBhMTgwZWMxYTQyMDM0ZDVjNGFlZDU3YWY1NjBmYzgzYSJ9fX0=
    Name: '&5&lReturn'
    Lore: []
```