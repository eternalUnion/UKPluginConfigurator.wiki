Every value in a configuration is stored as a field (such as `BoolField`, `ColorField`, `StringField`). Every field is contained in a `ConfigPanel` or `ConfigDivision` which is a child of config panel. The order of the creation of the fields matter, they will appear in the same order as they were created.

# `ConfigPanel`

ConfigPanel is a 'page' of fields. Every configurator has a root panel accessed trough `PluginConfigurator.rootPanel`. Since every panel is derived from `ConfigField`, panels can also contain other panels. They are drawn as a button on the ui which opens the page when pressed.

```c#
using PluginConfig.API;

// ...
private PluginConfigurator config;

private void Awake()
{
  config = PluginConfigurator.Create("My Mod's Name", "my_mods_guid");

  // Create a panel
  ConfigPanel panel = new ConfigPanel(config.rootPanel, "Panel Name", "panel_guid");
  // Create a color field in the root panel
  ColorField sampleColor = new ColorField(config.rootPanel, "Sample Color", "sample_color", new UnityEngine.Color(0.2f, 0.5f, 0.8f));
  // Create a boolean field in the panel
  BoolField sampleField = new BoolField(panel, "Sample Field", "sample_field", true);
}
```

| ![image1](https://user-images.githubusercontent.com/30156046/233226408-1f3fbc4b-81e4-4fd0-85ef-4ab7e1010533.png) | ![image2](https://user-images.githubusercontent.com/30156046/233226598-9e529df3-c22c-4afb-96ff-8c0a1e6fe122.png) |
| --- | --- |
| Root panel | Sub panel |

# `ConfigDivision`

ConfigDivision is a field container that does not have a different page. It is used to control multiple field's behavior at the same time.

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
    division.interactable = e.value;
  };
}
```

| ![image](https://user-images.githubusercontent.com/30156046/233227890-4cc36237-f6ec-40d0-a53a-bb9aedcee9fd.png) | ![image](https://user-images.githubusercontent.com/30156046/233227952-c6fca712-4507-4401-a674-852174a47dc1.png) |
| --- | --- |
| When enabled | When disabled |
