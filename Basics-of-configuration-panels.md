Every value in a configuration is stored as a config field (such as `BoolField`, `ColorField`, `StringField`). Every field is attached to a `ConfigPanel` or `ConfigDivision`. Panels are where the user interface of the fields are created. The order of the creation of the fields matter, they will appear in the same order as they were created.

# `ConfigPanel`

ConfigPanel is a 'page' of fields (a vertical list with a scroll bar in which fields are created). Every configurator has a root panel accessed trough `PluginConfigurator.rootPanel`. Fields take `ConfigPanel` in their constructor, which they attach themselves to. Since every panel is derived from `ConfigField`, panels can also contain other panels. They are drawn as a button on the root panel, which when clicked opens the child panel after closing the root panel.

```c#
using PluginConfig.API;

// ...
private PluginConfigurator config;

private void Awake()
{
  config = PluginConfigurator.Create("My Mod's Name", "my_mods_guid");

  // Create a panel
  ConfigPanel subPanel = new ConfigPanel(config.rootPanel, "Panel Name", "panel_guid");
  // Create a color field in the root panel
  ColorField sampleColor = new ColorField(config.rootPanel, "Sample Color", "sample_color", new UnityEngine.Color(0.2f, 0.5f, 0.8f));
  // Create a boolean field in the panel
  BoolField sampleField = new BoolField(subPanel, "Sample Field", "sample_field", true);
}
```

| ![image1](https://user-images.githubusercontent.com/30156046/233226408-1f3fbc4b-81e4-4fd0-85ef-4ab7e1010533.png) | ![image2](https://user-images.githubusercontent.com/30156046/233226598-9e529df3-c22c-4afb-96ff-8c0a1e6fe122.png) |
| --- | --- |
| Root panel | Sub panel |

# `ConfigDivision`

ConfigDivision is a container which is used to control fields attached to it. When a config division is hidden, every field attached to the division is also hidden. If the division is disabled, every field under it is disabled as well.

```c#
using PluginConfig.API;
using PluginConfig.API.Fields;

// ...
private PluginConfigurator config;

private void Awake()
{
  config = PluginConfigurator.Create("My Mod's Name", "my_mods_guid");

  // Create a boolean field
  BoolField enabler = new BoolField(config.rootPanel, "Enabled", "enabler", true);

  // Create a division
  ConfigDivision division = new ConfigDivision(config.rootPanel, "division");
  // Create multiple fields inside the division
  IntField sampleInt = new IntField(division, "Count", "count", 5);
  FloatField sampleFloat = new FloatField(division, "Range", "range", 12.5f);
  StringField sampleString = new StringField(division, "Name", "name", "V1");
  ColorField sampleColor = new ColorField(division, "Gun Color", "sample_color", new UnityEngine.Color(0.8f, 0.2f, 0.1f));
  // Add a listener to the enabler
  enabler.onValueChange += (BoolField.BoolValueChangeEvent e) =>
  {
    // Note how only the division is disabled, but all the fields attached to it are affected as well
    division.interactable = e.value;
  };
}
```

| ![image](https://user-images.githubusercontent.com/30156046/233227890-4cc36237-f6ec-40d0-a53a-bb9aedcee9fd.png) | ![image](https://user-images.githubusercontent.com/30156046/233227952-c6fca712-4507-4401-a674-852174a47dc1.png) |
| --- | --- |
| When enabled | When disabled |

## ConfigPanel menu types

Config panels provide several user interface templates, which are standard (no icon), icon (standard with a small icon next to it), big icon (higher standard with a larger icon) and button (same as ConfigButton but pressing it opens the panel)

```cs
// Example panel with icon
ConfigPanel panel = new ConfigPanel(config, "Icon panel", "icon_panel", PanelFieldType.StandardWithBigIcon);

// Set icon from sprite
panel.icon = mySprite;

// Or from a url
panel.SetIconWithURL($"file://{iconFilePath}");
```

## ConfigPanel events

Panels can be opened and closed externally. When opened/closed, `onPannelOpenEvent` and `onPannelCloseEvent` will be called. On open panel event takes a boolean parameter named `openedExternally` which is set to true if the panel is opened using `ConfigPanel.OpenPanel()` and false if the panel is opened by the user pressing the panel's button.

## Interactability

Just as any config field, panels can also be hidden or disabled. Note that disabling a panel while the user is in it will not kick the user from the panel, it will just hide the panel's open button. And disabling a panel will not hide the fields in it, use ConfigDivision for this purpose.