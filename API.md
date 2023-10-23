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

To send a message from the proxy to a spigot instance, use `SpigotServer#SendUnidented`. See the `SpigotServer` page for details.

### SendSync
`public ServerboundMessage.Response SendSync(ServerboundMessage msg, long timeout)`

The blocking implementation of `SendAsync`. This returns the `ServerboundMessage.Response` directly.

A timeout must be specified in **milliseconds**. If the request times out, a response with the `processed` field set to `false` will be returned.

### SubscribeServerbound
`public void SubscribeServerbound(String action, Consumer<InboundMessage> callback)`

**Proxy only**. This listens for a specific action from spigot instances, and takes a callback when a request with that action is received. For a request to be processed, the `action` parameter in `SubscribeServerbound` must match the `action` paramter when constructing `ServerboundMessage`.

See the **Types** section for an explanation on `InboundMessage`.

Example:
```java
YukiMessengerAPI api = plugin.GetApi();
api.SubscribeServerbound("myplugin.myaction", msg -> {
    getLogger().info("Message from " + msg.data.get("uuid").textValue()); // msg.data is a JsonNode in Jackson Databind
    // This part sends a response to that request. You'll understand it after reading the explanation on InboundMessage.
    msg.Squawk(new ObjectNodeBuilder().put("code", 1).finish());
});
```

### SubscribeClientbound
`public void SubscribeClientbound(String action, Consumer<JsonNode> callback)`

**Spigot only**. This listens for a specific action from the proxy, and takes a callback when a request with that action is received. For a request to be processed, the `action` parameter in `SubscribeClientbound` must match the `action` paramter when calling `SpigotServer#SendUnidented`.

The receiving Spigot server **cannot** respond to a message sent from the server.

See the **Types** section for an explanation on `SpigotServer`.

### GetServer
`public SpigotServer GetServer(Predicate<SpigotServer> pred)`

`public SpigotServer GetServer(String name)`

Gets a `SpigotServer` instance that matches the predicate/name.

### GetAllServers
`public List<SpigotServer> GetAllServers()`

Gets a list of all connected spigot instances, represented by `SpigotServer`s.