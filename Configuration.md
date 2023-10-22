Configuration of YukiMessenger is also extremely straightforward. Configure the host address and port used by the WebSocket service, and you're all set. By default, YukiMessenger uses port `8633`. Check if that port is blocked or occupied on your machine.

### Ident
In `config.yml` on the Spigot side, there is a field `ident` that needs to be configured. This is the name of the server this instance is running on. A corresponding server must be defined in BungeeCord's `config.yml`. Otherwise, the websocket connection from the Spigot-side plugin to Bungeecord will be rejected.

`ident` is defaulted to empty. If the `ident` field is left empty, the directory name of the Spigot `.jar` will be used.