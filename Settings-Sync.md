Control, lock, and synchronize user/client-scoped settings across your world.

### Important!
- The GM MUST save settings before applying lock/sync, otherwise it will lock/sync the value prior to save.
- All Locks / Sync will push when GM clicks "Save Changes" button on settings window.
- This feature relies on normal Foundry settings mechanics and BBMM’s sync layer. Modules with custom/nonstandard setting flows may not be fully controllable.
- It is recommended if you are going to change sync type (from Soft-lock to User Selected for example), that you first clear locks (default Shift + Right-Click) and save, then set new lock.

### What it does
Settings Sync lets a GM centrally manage user/client-scoped settings (both Core and Module settings that live on each user’s machine). You can:
- Hard-lock a setting to the GM’s value, hiding it from players. Can choose all players, or select specific players.
- Soft-lock a setting, will sync the players to the GM's value, but allow them to change after.
- Clear locks Remove all locks and return control of a setting back to all players.
If feature is disabled in Settings, BBMM will not sync, listen on sockets, or hide/lock player settings.
### Using Settings Sync
1. Open Configure Settings (Core or Module).
2. For any user/client setting, you’ll see additional BBMM controls (Exact actions for each gesture are configurable in BBMM’s settings.):
  - A Lock icon: 
    - Click → Select players to lock setting for.
    - Shift-click → Soft Lock
    - Right-click → Hard lock all players
    - Shift+Right → Clear lock
  - A Sync icon → will prompt to select players, then push the selected saved setting to selected players.

### Lock modes explained
**Hard Lock All** (Solid orange lock) or **Hard Lock Selected** (Blue person with lock)

> When the GM places a Hard lock on a setting, Players will not be able to see or change the setting; BBMM enforces the GM’s value. 

**Soft Lock** (Orange hollow lock)

> When the GM places a soft lock on a setting, it updates all players configuration to match. Players can see and adjust the setting, and their change is persistent across reloads and sessions. The GM must change this value, save the change, then re-engage the soft lock before the new value will overwrite the player's change when the player next logs in.

**Unlocked** (white unlocked lock)

> Players have normal control and their local values remain.