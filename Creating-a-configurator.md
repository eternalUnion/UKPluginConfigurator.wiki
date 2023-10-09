Plugin configuration is controlled trough `PluginConfig.API.PluginConfigurator`. Every plugin must use one instance of the configurator throughout the lifetime of the game instance.

```cs
using PluginConfig.API;

// ...
private PluginConfigurator config;

private void Awake()
{
  config = PluginConfigurator.Create("My Mod's Name", "my_mods_guid");
  // The GUID of the configurator must not be changed as it is used to locate the config file path
}
```
Now the plugin's entry exists in the plugin configurator panel

![](https://github.com/eternalUnion/UKPluginConfigurator/assets/30156046/e0eab759-f37e-4269-940e-96bda41749ea)

## Icon

Plugin menu has a square image which can be set with a sprite or from a url

```cs
// Set with a sprite
config.image = mySprite;

// Set from url
config.SetIconWithURL($"file://{localImageFilePath}");
```

## Toggling visibility and interactability

Plugin menu can be hidden or the config value can be disabled, which is usually used to hide internal configs which should not be modified by the user. Preset menu button can be disabled or hidden as well.

```cs
// Hide the config
internalConfig.hidden = true;

// Disable the menu button
internalConfig.interactable = false;

// Hide the preset button
config.presetButtonHidden = true;

// Disable the preset button
config.presetButtonInteractable = false;
```