Control, lock, and synchronize user/client-scoped settings across your world.

## Important!
- *As of v3.0.0 setting locks no longer use the gestures (click vs. right-click vs shift+click, etc.), also added the [Lock Manager](https://github.com/thejoester/bbmm/wiki/Lock-Manager).  
- The GM **MUST** save settings before applying a sync, otherwise it will sync the value prior to save to players.
- All Sync'd settings will push when GM clicks **"Save Changes"** button on settings window.

---

### Using Settings Sync/lock

1. Open **Configure Settings** (Core or Module).
2. For any *user/client* setting, you'll see additional BBMM controls:

    - A **Lock** icon:
      - clicking it opens a dialog where you choose the lock type (Hard Lock, Soft Lock, or Clear Lock) and the value to set for players.
      - clicking **"Stage Lock"** (or **"Unlock"**) in that dialog does not apply the lock right away, it queues the change and the icon updates to a dimmed/staged variant.
    - A **Sync** icon:
      -  left click will prompt to select players (will only show connected players); this also queues a push rather than sending it immediately.

3. Queued changes are only in memory until committed. Once at least one lock/soft-lock is queued, a green **"Apply N Pending Lock(s)"** button appears in the Settings window footer.
    - Clicking **Apply Pending Locks** commits all queued locks/unlocks immediately, without closing the Settings window.
    - Alternatively, clicking Foundry's own **Save Changes** button also commits all queued ops (same underlying apply step runs on form submit).
    - If the GM closes the Settings window without using either button, any queued (not-yet-applied) locks are discarded.
    - This applies to queued sync pushes too, either **Apply Pending Locks** or **Save Changes** will broadcast them to players; closing the window without clicking one discards the queued push.

See also [**Lock Manager**](https://github.com/thejoester/bbmm/wiki/Lock-Manager) for managing existing locks from a single window.

---

### Lock modes explained

**Hard Lock All (Solid orange lock) or Hard Lock Selected (Blue person with lock)**

> When the GM places a Hard lock on a setting, Players will not be able to change the setting.

**Soft Lock (Orange hollow lock)**

> When the GM places a soft lock on a setting, it updates all players' configuration to match. Players can adjust the setting, and their change is persistent across reloads and sessions. 

**Unlocked (white unlocked lock)**

> Players have normal control and their local values remain.
