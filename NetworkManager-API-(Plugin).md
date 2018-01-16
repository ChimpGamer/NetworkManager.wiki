
### Basic example of using the NetworkManager api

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

## Events
* CommandBlockerEven
* FilterEvent
* MsgEvent
* PunishmentEvent
* StaffChatEvent