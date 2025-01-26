# Introduction
Mod settings allow users to customize their experience and tailor the mod to their preferences. In this guide, we'll explore how to declare and utilize various types of mod settings for your mod.

# Initializing Mod Settings
Before declaring any settings, it's crucial to instantiate the settings using the `InstantiateSettings` method. Ensure this is done at the beginning of your `SettingsDeclaration` method:
```csharp
public override void SettingsDeclaration()
{
    base.SettingsDeclaration();
    InstantiateSettings();
}
```

# Adding Different Types of Settings
## Toggle
Toggle settings are for enabling or disabling a feature. Here's an example:

```csharp
AddToggle("ID", "name", defaultValue);
```
## Slider
Slider settings allow users to choose a value within a specified range. Example:

```csharp
AddSlider("ID", "name", minValue, maxValue, defaultValue, wholeNumbers);
```
## Dropdown
Dropdown settings provide a selection of predefined options. Example:

```csharp
values[0] = "Value 1";
values[1] = "Value 2";
values[2] = "Value 3";
AddDropdown("ID", "name", values[], defaultValue);
```
## Keybind
Keybind settings let users assign a keyboard key or combination to a function. Examples:

```csharp
AddKeybind("ID", "name", defaultPrimaryKey, defaultSecondaryKey); // there is also a version without secondary keys
```
## Input fields
Input fields let users write anything in a small box, which can later be read from the mod. Example:
```csharp
AddInput("ID", "name", defaultValue, placeholderText);
```

# Customizing Settings UI
You can add headers to group related settings:

```csharp
AddHeader("text");
```

A smaller header, called a disclaimer, is also available:
```csharp
AddDisclaimer("text");
```
This improves the organization and clarity of your mod settings.

# Settings-related methods
```csharp
OnSettingsSaved()
```
This method is ran every time the settings are saved.

```csharp
OnSettingsReset()
```
This method is ran every time the settings are reset.

```csharp
OnSettingsLoaded()
```
This method is ran every time the settings are loaded.

```csharp
OnSettingValueChanged("ID")
```
This method is ran every time a setting value is changed (and saved). To check for a specific setting, use:
```csharp
if(ID == "ExampleSettingID")
{
     // do stuff 
}
```

# Retrieving Setting Values
After users have configured settings, you can retrieve their values using the following functions:

## Dropdown Value:
```csharp
int dropdownValue = GetDropdownValue("ID");
```
## Toggle Value:
```csharp
bool toggleValue = GetToggleValue("ID");
```
## Slider Value:
```csharp
float sliderValue = GetSliderValue("ID");
```
## Primary Keybind:
```csharp
KeyCode primaryKeybind = GetPrimaryKeybind("ID");
```
## Secondary Keybind:
```csharp
KeyCode secondaryKeybind = GetSecondaryKeybind("ID");
```
## Input fields:
```csharp
string value = GetInputFieldValue("ID");
```
These functions retrieve the current values of the respective settings, allowing you to adapt your mod's behavior based on user preferences.
