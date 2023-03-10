Any plugin can implement and register a provider the same way as it was possible with Vault (TODO: instructions on wiki).

Tresor also automatically supports all plugins that support the Vault Permissions, Economy, and Chat services!

## Included and planed service providers

For convenience implementations of providers for the following popular plugins are provided directly in Tresor:

- [ ] LuckPerms (Permissions, Chat, UUID)
- [ ] BungeePerms (Permissions, Chat, UUID)
- [ ] GroupManager (Permissions, Chat, UUID)
- [ ] EssentialsX (Economy, Chat, UUID, Namechanges, Player Statuses, Regions)
- [x] CraftConomy3 (Economy)
- [ ] ChestShop (Item data storage, Protection)
- [ ] Bolt (Protection)
- [ ] LWCX (Protection)
- [ ] Lockette (Protection)
- [ ] WorldGuard (Regions, Protection)
- [ ] PlotSquared (Regions)
- [ ] RedProtect (Regions)
- [ ] Factions (Regions, Clans)
- [ ] Towny (Regions, Clans)
- [ ] PlaceholderAPI (Placeholders)
- [ ] MineDown (Component Parsing)
- [ ] MiniMessage (Component Parsing)
- [ ] LogBlock (Logging, UUID)
- [ ] CoreProtect (Logging, UUID)
- [x] AuthMe (Authentication)
- [x] MCAuthenticator (Authentication)
- [x] LibreLogin, *formerly LibrePremium* (Authentication)
- [x] OpeNLogin (Authentication)
- [x] nLogin (Authentication)

You want a plugin supported? [Open an issue](https://github.com/Minebench/Tresor/issues) or contact the plugin dev directly!

## Third-party Service Providers

Known other plugins that implement service providers themselves.

- EssentialsX (Legacy Economy)
- LuckPerms (Legacy Economy)

## Known Plugins depending on Tresor

Known third-party plugins that use Tresor/Vault providers in some way or another. If you are a dev then see here [how to hook into Tresor correctly](https://github.com/Minebench/Tresor/wiki/Hook-into-Tresor).

- ChestShop
- ... add your own