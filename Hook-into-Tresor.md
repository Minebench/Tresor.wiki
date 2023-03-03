# How to hook into Tresor

Tresor uses the ServiceManager which is built into Bukkit/Spigot/Paper.

## With the ServiceHook utility

E.g. if you want to hook into the ModernEconomy service you can use the ServiceHook utility like this in your onEnable:

```java
public class MyPlugin extends JavaPlugin implements Listener {
    private ServiceHook<ModernEconomy> economyHook;

    public void onEnable() {
        // create the hook
        economyHook = new ServiceHook<>(this, ModernEconomy.class);
    }

    public ModernEconomy getEconomy() {
        // get the provider from the hook, might return null if none exists!
        return economyHook.getProvider();
    }
}
```

This utility can be used for all services, not just Tresor ones!

## Manually

If you want to do the hooking manually then make sure to get the provider onEnable and then listen on the
ServiceRegisterEvent and ServiceUnregisterEvent! (This can be used for all services!)

```java
public class MyPlugin extends JavaPlugin implements Listener {
    private TresorAPI tresorApi = null;
    private ModernEconomy economy = null;

    private void onEnable() {
        updateEconomyProvider();
        // get the TresorAPI to make sure we use our extended services manager
        tresorApi = (TresorAPI) getServer().getPlugin("Tresor");
        // register the service events listener
        plugin.getServer().getPluginManager().registerEvents(this, this);
    }

    private void updateEconomyProvider() {
        // get the service provider registration for this plugin
        economy = tresorApi.getServicesManager().load(this, ModernEconomy.class);
    }

    @EventHandler
    public void onServiceRegister(ServiceRegisterEvent event) {
        if (event.getProvider().getProvider() instanceof ModernEconomy) {
            updateEconomyProvider();
        }
    }

    @EventHandler
    public void onServiceUnregister(ServiceUnregisterEvent event) {
        if (event.getProvider().getProvider() instanceof ModernEconomy) {
            updateEconomyProvider();
        }
    }
}
```