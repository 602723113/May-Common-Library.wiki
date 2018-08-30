## Simple
> this branch is about simple utils  

#### TitleUtils
> This util can Easy to send a title
```
// this method need ProtocolLib
void TitleUtils.sendTitle(Player player, Integer fadeIn, Integer stay, Integer fadeOut, String title, String subTitle);

Example:
  TitleUtils.sendTitle(Bukkit.getPlayer("Zoyn"), 2, 20, 2, "&aBig Title!", "&ehi~");
```  

#### ActionBarUtils
> This util can easy to send an actionbar
```
// this method need ProtocolLib
void ActionBarUtils.sendBar(Player player, String msg);

Example:
  ActionBarUtils.sendBar(Bukkit.getPlayer("Zoyn"), "&aHey!");
```

#### TabUtils
> This util can simply set up the player's tab
```
// this method need ProtocolLib
void setTab(@Nullable Player player, @Nullable String head, @Nullable String foot);

Example:
  TabUtils.setTab(Bukkit.getPlayer("Zoyn"), "&ai'm head!\nummm", "&ei'm foot!");
```
#### EntityUtils
> Just see methods...
```
// This method will take the player's nearest player
Player getTargetPlayer(Player player);

// This method takes advantage of the chunk to get the surrounding entities
List<Entity> getNearbyEntitiesList(Location loc, double radius)
// It's like it
Entity[] getNearbyEntitiesArrays(Location loc, double radius)
// This method will return a List<Player>
List<Player> getNearbyPlayersList(Location loc, double radius)
```
#### BasicUtils
#### BookUtils
#### BungeeCordUtils
#### FileUtils
#### InventoryUtils
#### ItemStackUtils
#### MathUtils
#### NameTagUtils
#### String Utils
#### TimeUtils
***

## Serializer
> this branch is about serializer utils   

#### BukkitObjectSerializerUtils
#### EffectsSerializerUtils
#### ItemSerializerUtils 
> When we want to save the items to a sql server, we need to serialize items to string, so this util can deal with it easily
```
ItemStack[] items = // your items;
String base64ItemData = ItemSerializerUtils.toBase64(items);

ItemStack[] dataToItems = ItemSerializerUtils.fromBase64(base64ItemData);
```
***

## Reflection
> this branch is about reflect utils  

#### ReflectionUtils
#### ConstructorFilter
#### FieldFilter
#### MethodFilter  

***

## NMS(net.minecraft.server)
> this branch is about nms utils  

#### NMSUtils
#### NBTUtils  
