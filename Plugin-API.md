## Available events
### Velocity API

#### ProxyRegisterEvent

```JAVA
@Subscribe
public void onRegister(ProxyRegisterEvent event){
  Player player = event.player();
}
```

#### ProxyLoginEvent
Event executed when a player logs in correctly.

```JAVA
@Subscribe
public void onLoginInProxy(ProxyLoginEvent event){
  Player player = event.player();
  RegisteredServer server = event.server();
}
```

#### PreSendOnLoginEvent (Cancellable)
Event executed just before sending a player to another server after logging in. You can cancel this event.

```JAVA
@Subscribe
public void onPlayerPreSend(PreSendOnLoginEvent event){
  RegisteredServer actualServer = event.getActualServer();
  RegisteredServer toSendServer = event.getSendServer();
  Player player = event.getPlayer();
  event.setResult(GenericResult.allowed());
}
```

#### ProxyLogoutEvent

```JAVA
@Subscribe
public void onPlayerLogout(ProxyLogoutEvent event){
  Player player = event.getPlayer();
}
```

#### ProxyUnregisterEvent

```JAVA
@Subscribe
public void onPlayerUnregister(ProxyUnregisterEvent event){
  Player player = event.getPlayer();
}
```

#### ProxyForcedUnregisterEvent

```JAVA
@Subscribe
public void onForcedUnregister(ProxyForcedUnregisterEvent event){
  Player player = event.getPlayer();
}
```

### Paper API

#### PreSendLoginEvent (Cancellable)

```JAVA
@EventHandler
public void onPreSend(PreSendLoginEvent event){
  Player player = event.getPlayer();
  boolean cancelled = event.isCancelled();
  event.setCancelled(true);
}
```

## Available Methods (Velocity)

```JAVA
// Random Player
Player player = event.getPlayer();

// Example predicate 
Predicate<Player> predicatePlayer = (player) -> player.getUsername().equals("4drian3d");

// Velocity plugin manager https://jd.papermc.io/velocity/3.0.0/com/velocitypowered/api/plugin/PluginManager.html
PluginManager pluginManager = proxy.getPluginManager();

// AuthmeVelocity API instance
AuthmeVelocityAPI api = pluginManager.getPlugin("authmevelocity")
    .flatMap(Optional::get)
    .map(AuthMeVelocityPlugin::getAPI)
    // You need to check if the AuthmeVelocity instance is available, here we use a direct method to make the explanation simpler
    .get();

// Check if the player is logged
boolean isPlayerLogged = api.isLogged(player);

// Check if the player was not logged
boolean isPlayerNotLogger = api.isNotLogged(player);

// Adds a player to logged players
// May return false if is already logged
boolean succesfullyAdded = api.addPlayer(player);

// Removes a player from logged players
// May return false if is not present
boolean succesfullyRemoved = api.removePlayer(player);

// Removes a player based on a condition
api.removePlayerIf(predicatePlayer);

// Check if the player is in auth server
boolean isInAuthServer = api.isInAuthServer(player)
```
