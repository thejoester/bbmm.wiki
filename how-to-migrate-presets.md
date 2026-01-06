## How To: Migrate presets
As of BBMM v0.6.0, module presets and settings presets are no longer stored per-world (local). All presets are now saved in persistent storage (global), which is shared across worlds.

Because of this change, existing presets from older worlds are not migrated automatically. This is intentional, to avoid accidental overwrites and to give you full control over what gets carried forward.

If you have presets created before v0.6.0 and want to keep using them, follow the steps below.

> [!NOTE]
> BBMM will only retain legacy per-world presets for a limited time. These older presets will remain available for the next few releases to allow ample time for migration. 
>
> After that period, the legacy preset data will be removed as part of a cleanup of world-level settings. If you wish to keep any existing presets, be sure to import them into persistent storage before this cleanup occurs.

## Step 1: Open the Migration Macros
BBMM provides macros specifically for exporting old presets and importing them into persistent storage.

`Manual Module Preset Migration` - Will let you choose which Module Presets to import from the current world into the persistent module storage that will be available in all worlds.

`Manual Setting Preset Migration` - Will let you choose which Settings Presets to import from the current world into the persistent module storage that will be available in all worlds.

## Step 2: Import Presets into Persistent Storage
When you run the macro, you will be shown a list of local presets available in the current world's settings.

Select the presets you wish to copy to global, and click "Import"

<img width="1088" height="415" alt="macro-migrate-presets" src="https://github.com/user-attachments/assets/efd7afda-8884-486b-83ec-460fc327a2d6" />


### Important Notes
- Importing presets does not overwrite anything automatically, any preset imported this way will have "(manual)" appended to the name, and if that already exists it will be renamed with a numerical value added to the name, for example "good-backup" would become "good-backup (manual) ", and then "good-backup (manual) 2" if that already existed, and so on.
- Once imported, presets are shared across all worlds using BBMM
- You only need to import each preset file once
- If you want to keep a backup, you can either:
  - Load the preset, then export to .json, or
  - the .json files can be copied from the `Data/modules/bbmm/storage/presets/` directory.

### Why This Change Exists
Persistent storage allows BBMM presets to:
- Survive world deletion or recreation
- Be reused across multiple campaigns / worlds

This migration step is a one-time task for existing presets.

If something doesn’t look right after importing, you can safely re-run the import macro or remove presets manually using the preset managers.

If you have any questions or need assistance please [open an issue](https://github.com/thejoester/bbmm/issues), or [contact me on Discord](https://discord.com/users/182349607190265857).