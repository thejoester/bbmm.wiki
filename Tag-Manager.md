# Tag Manager

The **Tag Manager** lets a GM create **tags** and **subtags** and assign them to modules, so the Manage Modules list can be grouped and filtered by your own categories (for example "Combat", "UI", or "PF2e / Core").

Tags are GM managed. They are stored per world and shared with all connected clients.

## Opening the Tag Manager

- **BBMM Toolbox:** open the Toolbox from the **BBMM** button in the header and pick the **Tag Manager** tab.
- **Manage Modules window:** click the **Tag Manager** button in the toolbar.

## Tags and subtags

- A **tag** is a top level category.
- A **subtag** belongs to a parent tag, for a second level of grouping (for example the tag "PF2e" with subtags "Core", "Content", "Automation").

### Create a tag

1. Type a name in the box at the top of the Tag Manager.
2. Click **Add** (or press Enter).

### Create a subtag

1. Under the tag you want, type a name in its subtag box.
2. Click **Add Subtag** (or press Enter).

### Rename or delete

- Each tag and subtag has **Rename** and **Delete** buttons.
- Deleting a **tag** also deletes its subtags and removes that tag from every module it was assigned to.
- Deleting a **subtag** keeps the module assigned to its parent tag; only the subtag part is removed.

## Assigning tags to modules

There are two ways to assign tags.

### One module at a time

1. In the **Manage Modules** window, click the **tag** button on a module's row.
2. Add or remove tags for that module.

> [!NOTE]
> The per-module dialog only lets you assign tags that **already exist**. To create new tags or subtags, use the Tag Manager.

### Many modules at once (Bulk Assign)

1. In the Tag Manager, click the **+** button next to the tag or subtag you want.
2. Select every module you want to assign it to.
3. Click **Save**.

The Bulk Assign dialog has a search filter (including by author name) and a **Select All Filtered** button to check every module currently shown.

## Filtering and grouping by tag

Once modules are tagged, the buttons at the top of the **Manage Modules** window let you **filter** or **group** the list by tag or subtag. Modules with no tags fall into an **Untagged** group.

## Import / Export

Your full tag set (tags, subtags, and module assignments) can be exported to a `.json` file and imported on another world from the **Import / Export** tool.

- Import is **additive**: new tags and assignments are merged with what you already have. Existing tags are not removed or overwritten.

## See also

- [Enhanced Module Management](https://github.com/thejoester/bbmm/wiki/Enhanced-Module-Management)
- [Import / Export](https://github.com/thejoester/bbmm/wiki/Import-%5C-Export)
