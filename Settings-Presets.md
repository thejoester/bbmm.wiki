Setting Presets allow you to save your current settings state into a preset.

This is useful when you switch between campaigns, test setups, or want to quickly return to a known-good configuration.

## How it works:
### Presets
- Save Preset: You can save the current settings state into a preset by typing a name and clicking "Save Current".
- Load Preset: You can load a saved preset by selecting a preset and clicking "Load".
- Update Preset: If you want to update an existing preset, select the preset and click update, this will save the current settings to the preset.
- Delete Preset: Deletes the preset (crazy I know!), this is not reversible!
- Import/Export: Presets are specific to the game world, to use a preset in another game world you can export/import.
### Import / Export
- Export: exports current settings state to a .json file. To export a specific preset you must load it first, then export to .json.
- Import: Imports .json file into a preset. When importing it will let you choose what to import:
  - "All Settings": imports everything from the .json
  - "Select Modules": Select which module settings to import.
  - "Select Settings": Select specific settings to import.
  - Note: Anything in the Exclusions will not be imported.
- Note: Once you import the preset, you must choose it and load it for it to be activated.

Also See: Hidden settings