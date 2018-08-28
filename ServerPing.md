## ServerPing
When we want to get the information of a server, we can use the ServerPing to get these information
- MOTD
- Players
- Favicon
- Version

```
ServerPing serverPing = new ServerPing("mc.hypixel.com");
serverPing.pingServer();
ServerPingReply reply = serverPing.getReply();
```