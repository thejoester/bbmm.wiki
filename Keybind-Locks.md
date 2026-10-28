Since keybinds are client settings by default, any time cache is cleared, or a new browser or computer is used, the keybinds reset to defaults. The **Keybind Locks** feature of BBMM allows a GM or Player to save keybinding preferences that will be re-enforced on load so they stop reverting.

Pick any registered keybinding (Core or from a module), then either clear the binding, or set it to a key you prefer.

You'll find it as the **Keybind Locks** tab in the [BBMM Toolbox](https://github.com/thejoester/bbmm/wiki#bbmm-toolbox).

<img width="1252" height="694" alt="image" src="https://github.com/user-attachments/assets/f70dccab-e334-4cdf-a2a0-3ae2bc1b6317" />

## Lock types

**Clear (unbind)**

> Keeps the action unbound. Use this for keys you never want assigned, so a module that tries to grab them on load can't.

**Set to key**

> Forces the action to the key (or keys) you capture. You can add more than one binding for the same action, or remove one with the x on its chip.

## Adding a lock

1. Open the **Keybind Locks** tab and click **Add** in the section you want (Baseline or Personal).
2. Narrow the list with the namespace dropdown, or search by action name or by the key it's currently bound to.
3. Click the action to select it.
4. Choose **Clear (unbind)** or **Set to key**. For Set to key, capture at least one key.
5. Click **Add Lock**. The lock appears in the list; nothing is saved until you click **Save & Apply**.

## Baseline vs. Personal

**Baseline - applies to everyone (GM only)**

> Pushed to every connected player and re-applied on each client's load. Use this to set defaults for the whole table. A player's personal lock for the same action overrides it.

**Personal - only you**

> Applies only to you and overrides the baseline for the same action. Every player (and the GM) can add personal locks, so you can tailor your own keys while still getting the GM's defaults for everything else.

Players also see a read-only **GM-Enforced Locks** list, so it's clear which keys are coming from the GM.

## Saving and pushing

- **Save & Apply** stores your locks and applies them right away. Players: this saves your personal locks. GM: this also saves the baseline.
- **Push to players** (GM only) sends the current baseline to everyone online immediately, rather than waiting for their next load.

Locks re-apply each load. You can still change a key during play; it resets on your next reload. Your personal locks always win over the GM's baseline.
