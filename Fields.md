# `ConfigField`
Every field is derived from the `ConfigField` abstract class.
## `displayName`
Usually the text displayed on the ui (name of the field, header text)
## `guid`
The identifier of the field. This value is used to find the value of the field in the configuration file. This value should not be changed after release and must be unique for every field.
## `hidden`
If set to true, the field's ui component will not be rendered
## `interactable`
If set to false, the value of the field cannot be changed from the ui
## `rootConfig` and `parentPanel`
Pointers to the plugin's configurator instance and the panel containing the field

***

# Decorator Fields (`PluginConfig.API.Decorators`)
## ConfigHeader
Used to create a text above the fields. `text`, `textSize` and `textColor` can be set to change how the header looks. If interactable is set to false, color of the text will be halved to give a 'disabled' look.

# Value Fields (`PluginConfig.API.Fields`)
## Common Properties
Most of the fields have several members in common.

`defaultValue` is the fallback value used in case the field does not exist in the config or its value in the config is not valid.

`value` is the current value stored in the field. This property is set from the config as soon as the field is constructed (if the value is not in the config or the value is invalid, defaultValue is used. Else, config value is used).

`onValueChange` event is triggered once the value is changed in the ui. This event contains an event argument called `FieldType.{field type}ValueChangeEvent`, which contains a `value` field for the new value (if this field is changed, new value will also be changed) and a `canceled` field (if set true, field will not be changed). This event will not be triggered after setting 'value' of the field, and can be triggered by `TriggerValueChangeEvent` which will call the event with the current value.

## `BoolField`
A field which has a checkbox ui component that can store boolean values.
## `IntField`, `FloatField`
A field which has an input box ui component that can store numerical values.

These fields have `minimumValue` and `maximumValue` components which can be used to set boundaries for the value. If an invalid value is input, `setToNearestValidValueOnUnvalidInput` is checked. If `setToNearestValidValueOnUnvalidInput` is true, the value will be set to the nearest valid value (either min or max value) and `onValueChange` event will be called. Else, the value will be reverted and the event will not be called. The default value must be in the boundaries of the `minimumValue` and `maximumValue`.

## `StringField`
A field which has an input box that can store a single line of string

This field has a `allowEmptyValues` field (set to false by default) which invalidates empty space strings. If `allowEmptyValues` is set, the `defaultValue` must not be an empty string.

## `EnumField<T>`
A field which has a dropdown list which contains the name of the values of the enum T.

Configuration stores the name of the enum. For this reason, identifier of the values of the enum must not be changed after release. The order and the value of the enum can be changed.

This field has a `SetEnumDisplayName` function which can be used to change the display name of the value in the enum in the dropdown list.
```c#
enum TestEnum
{
  SampleText,
  SecondElement,
  Third
}

EnumField<TestEnum> field = new EnumField<TestEnum>(config.rootPanel, "Name of the field", "field_guid", TestEnum.SampleText);
field.SetEnumDisplayName(TestEnum.SampleText, "Sample Text");
```

## `ColorField`
A field which has a 3-slider rgb color picker ui component