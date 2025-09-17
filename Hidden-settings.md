By default the settings preset manager will only save / import / export the un-hidden settings. You can manually configure what hidden settings you wish to include in presets and exports using the Inclusion Manager. Use this tool with caution! Please see below for more information!

## Why is data hidden?
Many modules (and even Foundry itself) store part of their information in hidden settings.

These settings:
- Are not meant to be clicked or changed directly.
- Help keep the Configure Settings menu uncluttered.
- Prevent confusion about options that aren’t useful for players or GMs to edit manually.

Behind the scenes, hidden settings are stored in your world’s database (.db) file. There are two main reasons Foundry and modules use them:
- Background bookkeeping
Modules often need to remember things from one session to the next — like combat states, world time/date, cached module data, or other internal states. Since you don’t need to interact with these directly, they are kept hidden and managed automatically.
- Custom configuration windows
Some modules don’t list all their settings in the main Configure Settings menu. Instead, they provide a button that opens a custom window or manager (for example, Foundry’s own Configure Interface option). The underlying settings for those windows are hidden so they don’t clutter the main menu, but they still exist and can be saved.

## Why do we need to include hidden settings?
Even though they’re invisible in the menu, hidden settings often hold data for the state of a module. Things like saved preferences, remembered choices, or tracking information.

This includes the settings tied to custom configuration windows (like advanced managers or setup pages). If these hidden values aren’t included, a module may lose part of its setup when you load a saved preset or import from a .json backup.

By including hidden settings in presets/exports, you ensure that all module options — both visible and hidden, including those in custom windows — are preserved so everything continues working exactly as you configured it.

## Why not just save/export all hidden data?
Not all hidden data should be preserved. Some hidden values are temporary or session-based (e.g., live combat trackers, transient caches, current world time). Restoring those over a different session can cause errors, weird behavior, or even data loss.

**IMPORTANT:** BBMM does not auto-save this kind of temporary “state” data by default out of caution, so that it won’t overwrite live game state when you restore.

You can include specific hidden settings in a preset if you know they’re safe to restore, but it’s advised to add settings cautiously and focus on stable, configuration-type values.

### Macro to help determine which hidden data to add to the inclusion manager
You can preview the data that is stored in these settings using the compendium macro: `BBMM: Game Settings Inspector`. This macro will let you view each modules settings.

**How to use:**

- Run the macro
- select module from drop-down on top left:
<img width="814" height="459" alt="macro-settings-inspector" src="https://github.com/user-attachments/assets/9913f129-956a-4f4e-9a13-734f971c0a4a" />

- It may take a second for data to load depending if the module has large data items.
- Once data loads you will see the data for this module that is saved in your world. If visibility is Config this means it is visible in the settings menu and BBMM will save/export it by default. If it is Hidden then it will not. you can see the data that is stored in each setting.
  - For some settings the data will be quite large and is not all displayed. Clicking the value field will expand this, and you can copy or collapse it back.
<img width="1178" height="300" alt="macro-settings-inspector-2" src="https://github.com/user-attachments/assets/1d10346b-7cd4-4a9f-9719-cce1383c8d99" />
  
  - This should give you an idea based on the setting name (key) and the value.
  - If you are in doubt, leave it out.

Also, please feel free to ask advice in the [Issues Page](https://github.com/thejoester/bbmm).