## API Object
Ideally, all API calls should be made through the `YukiMessengerAPI` object. The API object can be acquired by calling `YukiMessenger#GetApi()` on the plugin instance. For example:
```java
YukiMessenger plugin = (YukiMessenger) Bukkit.getServer().getPluginManager().getPlugin("YukiMessenger");
YukiMessengerAPI api = plugin.GetApi();
```

## Methods
### SendAsync
`public void SendAsync(ServerboundMessage msg, Consumer<ServerboundMessage.Response> callback)`

**Spigot only**. This methods sends a message to Bungeecord, and expects a response if `callback` is not null. See the **Types** section for an explanation on `ServerboundMessage` and the `ObjectNodeBuilder` utility.

Example:
```java
YukiMessengerAPI api = plugin.GetApi();
api.SendAsync(new ServerboundMessage("myplugin.myaction", new ObjectNodeBuilder()
    .put("uuid", player,getUniqueId().toString())
    .put("anotherValue", 2)
    .finish()), response -> {

        if (!repsonse.processed) {
            // either the message did not reach the server, or there was an error on the server whilst processing it.
            player.sendMessage("The operation could not be processed");
            return;
        } else player.sendMessage("OK!");
    }
);
```