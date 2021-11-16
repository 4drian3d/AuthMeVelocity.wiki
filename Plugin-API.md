## Available events

### ProxyLoginEvent
Event executed when a player logs in correctly.

```JAVA
@Subscribe
public void onLoginInProxy(ProxyLoginEvent event){
  Player player = event.player();
  RegisteredServer server = event.server();
  
  if(player.getUsername().equals("Pablo") || server.equals(otherServer)){
    doSomething(player, server);
  }
}
```

### PreSendOnLoginEvent
Event executed just before sending a player to another server after logging in. You can cancel this event.

```JAVA
@Subscribe
public void onPlayerPreSend(PreSendOnLoginEvent event){
  RegisteredServer actualServer = event.getActualServer();
  RegisteredServer toSendServer = event.getSendServer();
  Player player = event.getPlayer();

  if(doSomethingWithThePlayer(player, actualServer, toSendServer)){
    event.setResult(GenericResult.DENIED);
  }
}
```

## Available Methods

```JAVA
// Random Player
Player player = event.getPlayer();

// Example predicate 
Predicate<Player> predicatePlayer = player -> playerIsInServerX(player);

// Check if the player is logged
boolean isPlayerLogged = AuthmeVelocityAPI.isLogged(player);

// Adds a player to logged players
// May return false if is already logged
boolean succesfullyAdded = AuthmeVelocityAPI.addPlayer(player);

// Removes a player from logged players
// May return false if is not present
boolean succesfullyRemoved = AuthmeVelocityAPI.removePlayer(player);

// Removes a player based on a condition
AuthmeVelocityAPI.removePlayerIf(predicatePlayer);
```
