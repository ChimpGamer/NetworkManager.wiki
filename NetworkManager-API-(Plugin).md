
### Basic example of using the NetworkManager api

#NetworkManager BungeeCord

```
public class ExampleAPI {
    private NetworkManager networkManager;
    private NetworkManagerAPI networkManagerAPI;

    public ExampleAPI() {
        Plugin plugin = ProxyServer.getInstance().getPluginManager().getPlugin("NetworkManager");
        if(plugin != null) {
            networkManager = (NetworkManager)plugin;
            networkManagerAPI = networkManager.getNetworkManagerAPI();
        }
    }

    public Player getPlayer(UUID uuid) {
        return getNetworkManagerAPI().getPlayer(uuid);
    }

    public Player getPlayer(String username) {
        return getNetworkManagerAPI().getPlayer(username);
    }
    
    public PermissionPlayer getPermissionsPlayer(UUID uuid) {
        return getNetworkManager().getPermissionManager().getPermissionPlayer(uuid);
    }

    public String getPlayerNickname(String username) {
        return getNetworkManagerAPI().getPlayer(username).getNickname();
    }
    
    public ArrayList<Group> getPlayerGroups(UUID uuid) {
        return getPermissionsPlayer(uuid).getGroups();
    }

    private NetworkManager getNetworkManager() {
        return networkManager;
    }

    private NetworkManagerAPI getNetworkManagerAPI() {
        return networkManagerAPI;
    }
}
```

## Events (BungeeCord)
* AdminChat
* ChatLogEvent
* CommandBlockerEven
* FilterEvent
* HelpOPEvent
* NicknameChangeEvent
* PrivateMessageEvent
* PunishmentEvent
* StaffChatEvent

#NetworkManagerBridge Spigot

```
public class ExampleAPI {
    private NetworkManagerBridge networkManagerBridge;
    private NetworkManagerBridgeAPI networkManagerBridgeAPI;

    public ExampleAPI() {
        Plugin plugin = Bukkit.getPluginManager().getPlugin("NetworkManagerBridge");
        if(plugin != null) {
            networkManagerBridge = (NetworkManagerBridge)plugin;
            networkManagerBridgeAPI = networkManagerBridge.getNetworkManagerBridgeAPI();
        }
    }

    public Player getPlayer(UUID uuid) {
        return getNetworkManagerBridgeAPI().getPlayer(uuid);
    }

    public Player getPlayer(String username) {
        return getNetworkManagerBridgeAPI().getPlayer(username);
    }

    public PermissionPlayer getPermissionsPlayer(UUID uuid) {
        return getNetworkManagerBridgeAPI().getPermissionManager().getPermissionPlayer(uuid);
    }

    public String getPlayerNickname(String username) {
        return getPlayer(username).getNickname();
    }
    
    public String getPlayerTag(UUID uuid) {
        return getPlayer(uuid).getTag();
    }

    public List<Group> getPlayerGroups(UUID uuid) {
        return getPermissionsPlayer(uuid).getGroups();
    }

    private NetworkManagerBridge getNetworkManagerBridge() {
        return networkManagerBridge;
    }

    private NetworkManagerBridgeAPI getNetworkManagerBridgeAPI() {
        return networkManagerBridgeAPI;
    }
}
```