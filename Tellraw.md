## Tellraw
When we want to make a tellraw json, you can use md_5's TextCompount, but i think somebody still don't know how to use it, so i create this Util, make this thing easier. let's see the code below.

```
Tellraw tellraw = new Tellraw("§aTest")
        .addHover("§a23333\n§6test")
        .addAnotherTellraw(" §lclick me to show the suggest command")
        .showCommandInChatBar("/test")
        .addAnotherTellraw("§6 click me to run the command")
        .excuteCommand("/say 123")
        .addAnotherTellraw(" §a§lShow Item!")
        .showItem(player.getItemInHand()) // show_item
        .addAnotherTellraw("  §bClickMeToOpenAUrl!")
        .openUrl("https://github.com/602723113/May-Common-Library") // open_url
        .addAnotherTellraw("     §cThe man who killed you!")
        .showEntity("§6This is the id of entity", "§aThis is the name of entity", "This is the type of entity"); // show_entity
tellraw.send(player);
```
![HoverMessage](https://i.loli.net/2018/08/28/5b84bccf714eb.png)
![SuggestCommand](https://i.loli.net/2018/08/28/5b84bcee845c0.png)
![RunCommand](https://i.loli.net/2018/08/28/5b84bcf95dbb5.png)
![ShowItem](https://ws1.sinaimg.cn/large/a1da86degy1fvc8w02k05j20na04v75m.jpg)
![OpenUrl](https://ws1.sinaimg.cn/large/a1da86degy1fvc8vztdyxj20o60efjyg.jpg)
![ShowEntity](https://ws1.sinaimg.cn/large/a1da86degy1fvc8vvm4m2j20cz02jaa8.jpg)