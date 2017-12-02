# Utils
> this page will teach you how to play these Utils  

### TitleUtils
```
// this method need ProtocolLib
TitleUtils.sendTitle(Player player, Integer fadeIn, Integer stay, Integer fadeOut, String title, String subTitle);

Example:
  TitleUtils.sendTitle(Bukkit.getPlayer("Zoyn"), 2, 20, 2, "&aBig Title!", "&ehi~");
```  

### ActionBarUtils
```
// this method need ProtocolLib
ActionBarUtils.sendBar(Player player, String msg);

Example:
  ActionBarUtils.sendBar(Bukkit.getPlayer("Zoyn"), "&aHey!");
```