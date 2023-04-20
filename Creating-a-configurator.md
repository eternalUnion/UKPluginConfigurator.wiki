Plugin configuration is controlled trough `PluginConfig.API.PluginConfigurator`. Every plugin must use one instance of the configurator throughout the lifetime of the game instance.

```c#
using PluginConfig.API;

// ...
private PluginConfigurator config;

private void Awake()
{
  config = PluginConfigurator.Create("My Mod's Name", "my_mods_guid");
}
```

The GUID of the configurator must not be changed as it is used to locate the config file path (BepInEx/config/PluginConfigurator/{guid}).