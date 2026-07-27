# Import / Export

The **Import / Export** tool moves BBMM data in and out as `.json` files, so you can back things up or share them between worlds. It handles module presets, settings presets, inclusion/exclusion lists, module tags, and your keybindings.

## Opening it

- **BBMM Toolbox:** open the Toolbox from the **BBMM** button in the header and pick the **Import / Export** tab.
- It is also reachable from the **Import / Export** button in the Configure Settings menu.

The tool is role aware: GMs see every option below, players see the ones that apply to them (their own keybindings and personal settings presets).

## What you can import and export

### Module Presets
- **Export:** you are prompted to export **all** presets or a **single** preset to a `.json` file.
- **Import:** adds the presets from a file. If a preset name already exists, the imported one is **renamed** rather than overwriting.

### Settings Presets
- **Export:** export **all** presets or a **single** preset.
- **Import:** merges into your existing presets, renaming on a name clash. Older single preset export files are converted to the current format automatically.

> [!NOTE]
> Importing a preset does **not** apply it. After importing, open the preset manager and **Load** the preset you want.

### Inclusion / Exclusion lists
- **Export:** writes your inclusion and exclusion lists (both) to a file.
- **Import:** **additive**, it adds to your existing lists and never removes entries.
- You can share and find community lists on the [Inclusion / Exclusion Submissions discussion](https://github.com/thejoester/bbmm/discussions/categories/inclusion-exclusion-submissions).

### Module Tags
- **Export:** writes all tags, subtags, and module assignments to a file.
- **Import:** **additive**, merges tags and assignments with what you already have. Existing tags are not removed or overwritten.

### Keybindings
- **Export:** exports only the **current user's** keybindings. It does not include world settings, presets, or any other user's keybindings.
- **Import:** imports keybindings for the current user only.

> [!WARNING]
> Importing keybindings **overwrites** your current keybinding configuration entirely. A reload may be needed for the changes to take effect.

## See also

- [Module Presets](https://github.com/thejoester/bbmm/wiki/Module-Presets)
- [Settings Presets](https://github.com/thejoester/bbmm/wiki/Settings-Presets)
- [Inclusion & Exclusion Manager](https://github.com/thejoester/bbmm/wiki/Inclusion-%5C-Exclusion-Manager)
- [Tag Manager](https://github.com/thejoester/bbmm/wiki/Tag-Manager)
