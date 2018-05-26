
https://github.com/ChimpGamer/NetworkManager/tree/master/Pluggie/API-s

### Basic example of using the NetworkManager api

#NetworkManager (At least v2.1.7) BungeeCord

```java
public class ExampleAPI {
    private NetworkManagerPlugin networkManager;

    public ExampleAPI() {
        Plugin plugin = ProxyServer.getInstance().getPluginManager().getPlugin("NetworkManager");
        if(plugin != null) {
            networkManager = (NetworkManager)plugin;
        }
    }

    public CacheManager getCacheManager() {
        return getNetworkManager().getCacheManager();
    }

    public Player getPlayer(UUID uuid) {
        return getCacheManager().getCachedPlayer().getPlayer(uuid);
    }

    public Player getPlayer(String username) {
        return getCacheManager().getCachedPlayer().getPlayer(username);
    }

    public PermissionPlayer getPermissionsPlayer(UUID uuid) {
        return getNetworkManager().getPermissionManager().getPermissionPlayer(uuid);
    }

    public String getPlayerNickname(String username) {
        return getPlayer(username).getNickName();
    }

    public List<Group> getPlayerGroups(UUID uuid) {
        return getPermissionsPlayer(uuid).getGroups();
    }

    private NetworkManagerPlugin getNetworkManager() {
        return networkManager;
    }
}
```

## Events (BungeeCord)
* AdminChat
* ChatLogEvent
* CommandBlockerEvent
* FilterEvent
* GroupPermissionExpiredEvent
* HelpOPEvent
* LanguageChangeEvent
* NicknameChangeEvent
* PlayerGroupExpiredEvent
* PlayerPermissionExpiredEvent
* PrivateMessageEvent
* PunishmentEvent
* ReportCloseEvent
* StaffChatEvent

#NetworkManagerBridge (At least v1.8.6) Spigot

```java
public class ExampleAPI {
    private NetworkManagerPlugin networkManagerBridge;

    public ExampleAPI() {
        Plugin plugin = Bukkit.getPluginManager().getPlugin("NetworkManagerBridge");
        if(plugin != null) {
            networkManagerBridge = (NetworkManagerPlugin) plugin;
        }
    }

    public CacheManager getCacheManager() {
        return getNetworkManagerBridge().getCacheManager();
    }

    public Player getPlayer(UUID uuid) {
        return getCacheManager().getCachedPlayer().getPlayer(uuid);
    }

    public Player getPlayer(String username) {
        return getCacheManager().getCachedPlayer().getPlayer(username);
    }

    public PermissionPlayer getPermissionsPlayer(UUID uuid) {
        return getNetworkManagerBridge().getPermissionManager().getPermissionPlayer(uuid);
    }

    public String getPlayerNickname(String username) {
        return getPlayer(username).getNickName();
    }

    public String getPlayerTag(UUID uuid) {
        return getPlayer(uuid).getTag();
    }

    public List<Group> getPlayerGroups(UUID uuid) {
        return getPermissionsPlayer(uuid).getGroups();
    }

    private NetworkManagerPlugin getNetworkManagerBridge() {
        return networkManagerBridge;
    }
}
```