# Lock Manager

Browse, lock, and manage user/client-scoped settings from a single window, including hidden settings not visible in the normal settings panel.

Open it from the **Settings Locks** tab in the [BBMM Toolbox](https://github.com/thejoester/bbmm/wiki#bbmm-toolbox).

---

### ⚠ ADVANCED TOOL - USE WITH CAUTION ⚠

Locking a setting to an incorrect value (especially objects or JSON data) can break a module or the game. Only lock settings you understand, and **ALWAYS MAKE A BACKUP FIRST!**

## The Lock Manager window

The Lock Manager shows all settings that currently have a lock or soft lock applied, and the value that it is locked to.

- **Lock Type** - shows whether the setting is **Locked** (enforced, users cannot change it) or **Soft Locked** (resets to the locked value on save/sync, but users can change it). Use the dropdown to switch between the two.
- **Locked Value** - the value the setting is locked to.
- **Edit** - opens the lock editor for that setting, the same editor you get from clicking a lock in the settings window. From here you can change the locked value, switch between Hard and Soft lock, or remove the lock.
- **Add Lock(s)** - opens the Add Locks window (see below).

Locks always apply to every non-GM player.

## Adding locks

Clicking **Add Lock(s)** opens a browser of all lockable user/client-scoped settings, organized by module namespace.

- Use the **namespace dropdown** to switch between Core, System, or module settings.
- Use the **filter box** to search by setting name.
- Each row shows the setting name, its current value (editable), and two buttons:
  - **Lock** - locks the setting to the value shown. Users cannot change it.
  - **Soft Lock** - soft-locks the setting. Users can change it temporarily, but it reverts on the next sync/save.
- For settings whose value is a complex object or array, click **Edit JSON...** to open a full editor before locking.
- Enable **Include unlabeled settings** to show settings with no readable display name. These are typically internal module values and should only be locked with caution.
- Clicking Lock or Soft Lock will stage the lock, not apply it immediately. Click **Save Locks** to apply all staged locks at once.

## Also see

- [**Settings Sync**](https://github.com/thejoester/bbmm/wiki/Settings-Sync) - for lock types and how locks interact with the settings panel.
- [**Lock Preset Manager**](https://github.com/thejoester/bbmm/wiki/Lock-Preset-Manager) - to save and reapply a set of locks as a preset.