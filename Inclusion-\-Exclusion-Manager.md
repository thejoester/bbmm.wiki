## ⚠ USE THIS TOOL WITH CAUTION ⚠
Please see [Hidden settings](https://github.com/thejoester/bbmm/wiki/Hidden-settings) for more information!

> [!NOTE]
> *As of v0.7.0 The Inclusions and Exclusions managers have been merged into one tool.

Inclusions and Exclusions affect what is saved and applied for [**Settings Presets**](https://github.com/thejoester/bbmm/wiki/Settings-Presets) and [**Exports**](https://github.com/thejoester/bbmm/wiki/Import-%5C-Export).

### Exclusions

The purpose of Exclusions is to ensure that the added setting(s) (or all module settings for a module that is added) are prevented from being applied when you load a [**Settings Preset**](https://github.com/thejoester/bbmm/wiki/Settings-Presets) or [Export](https://github.com/thejoester/bbmm/wiki/Import-%5C-Export). Keep the following in mind for Exclusions:

- Exclusions are intended for non-hidden ("visible") settings. Adding [**hidden settings**](https://github.com/thejoester/bbmm/wiki/Hidden-settings) will not cause any issues, but is not needed as hidden settings are not saved to a [settings preset](https://github.com/thejoester/bbmm/wiki/Settings-Presets) by default.
- All visible settings, and settings added to Inclusions, are always saved to a [**Settings Preset**](https://github.com/thejoester/bbmm/wiki/Settings-Presets) and [**Export**](https://github.com/thejoester/bbmm/wiki/Import-%5C-Export); they will not be applied when loading the preset, or Importing. This is by design so that if you remove an Exclusion, then load a settings preset that was previously saved, the value will still be there.
- Excluding a module will exclude ALL settings for that module!
- Exclusions will take priority! If you exclude a module, but add a setting from that module to Inclusions, it will still be ignored.

### Inclusions

The purpose of Inclusions is to add [**hidden settings**](https://github.com/thejoester/bbmm/wiki/Hidden-settings) (or all settings from an entire module if the module is included) to the [**settings preset**](https://github.com/thejoester/bbmm/wiki/Settings-Presets) and [**Exports**](https://github.com/thejoester/bbmm/wiki/Import-%5C-Export), which are not saved by default. Keep the following in mind for Inclusions:

- Inclusions are intended for [**Hidden settings**](https://github.com/thejoester/bbmm/wiki/Hidden-settings) as non-hidden settings are saved/exported by default. Adding non-hidden ("visible") settings will not cause issues, but is not needed.
- It is not recommended to include a whole module unless you are **very very sure** that you want to include all settings in an export or preset. Restoring some hidden settings could potentially result in loss of data! Again, please see [**Hidden settings**](https://github.com/thejoester/bbmm/wiki/Hidden-settings) for more information!

### Other Notes

- If a setting text is in Orange, that signals that the data for that setting is larger, indicating there is a higher chance that it contains data that may not be recommended to include. Please see [**Hidden settings**](https://github.com/thejoester/bbmm/wiki/Hidden-settings) for more information!


<img width="70%" height="70%" alt="image" src="https://github.com/thejoester/bbmm/blob/main/docs/img/inclusions-exclusions1.webp?raw=true" />


<img width="70%" height="70%" alt="image" src="https://github.com/user-attachments/assets/96d5cce5-3376-4dc2-9ce6-88981b4cf7c2" />
