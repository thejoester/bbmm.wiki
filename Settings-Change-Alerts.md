Settings change alerts watch for when your live world settings drift away from the last settings preset that you saved or loaded with BBMM. When BBMM spots a difference on load, it shows you a short alert naming the preset and how many settings changed, so you can decide whether to update the preset, save the new settings as a new preset, or restore the preset's values.

It's a passive safety net. Nothing is changed or restored for you automatically. See below to learn more about this feature.

## What this covers

The drift check only watches settings that are actually in your preset. The preset holds the settings you chose to track, so anything it reports is meaningful rather than noise. The flip side is that a setting left out of the preset can't be flagged as changed or brought back by reloading the preset.

This matters most for the cache-clear case. If you're relying on a preset to restore your client settings after a reset, make sure that preset actually includes the client settings you care about, or they'll be lost with nothing to put them back.

## Why am I seeing this?

![Settings Changed Alert](
https://github.com/thejoester/bbmm/blob/main/assets/readme/settings-change-alert.webp)

BBMM is warning you because your current settings no longer match the settings preset you last saved or loaded. The alert tells you which preset was last loaded or saved, and how many settings differ, and lets you decide what to do about it.

## Why settings drift

**You changed something**

> Any setting you adjusted during play that is also tracked in your preset will show up as a difference. That is usually fine and expected; the alert is a reminder to update your preset, or save a new preset if you want to keep that change in a preset that you can use in other worlds, or to restore later.

**A browser cache clear**

> [Client-scoped settings live in your browser's local storage](https://foundryvtt.com/article/settings/), not in the world. If you clear your cache, switch browsers, or sign in from a different machine, those settings reset to their defaults. Because BBMM does not lock settings for the GM, nothing restores them automatically. This alert catches that on your next load and notifies you that settings have changed, so if you want you can reload that preset and restore the settings.

## What you can do

The alert gives you a few actions:

- **Review Changes** opens a side-by-side preview of every setting that differs, labelled by scope (world, user, or client), so you can see exactly what changed.
- **Open Presets** will open the BBMM Toolbox to the settings presets tab, so that you can update the preset, save a new one, or restore the settings by loading the preset.
- **Remind Me** snoozes the alert until the next day (server time). It won't bother you again today, even across reloads, and checks again on your first load tomorrow. Use this when you'll deal with the drift later.
- **Ignore** hides the settings currently listed, so those specific settings won't alert again. Other settings, including ones that change later, will still alert. Saving or loading a preset clears the ignore list and re-arms the check for everything. It does not turn the feature off.

## Turning it off

If you don't want this check at all, turn off **Alert on Settings Drift** in BBMM's module settings. It is on by default.

![Setting](https://github.com/thejoester/bbmm/blob/main/assets/readme/settings-drift-alert.webp?raw=true)

## Troubleshooting

**Issue:** you are alerted to a changed setting immediately after applying a preset

**Resolution:** Load the preset, then immediately update it.

> Some settings store structured data rather than a simple toggle or a single choice. A system or module update can change the shape of that data or its default values, so your live value no longer matches what the preset captured, even though you never touched the setting. When that happens, updating the preset re-captures the current shape and clears the alert.

**Issue:** you are constantly alerted about the same setting(s) every session

**Resolution:** Consider adding this setting to exclusions, or remove it from inclusions as it may be a setting that should not be saved in a preset. If you would like help or advice about a particular setting, you can [open an discussion post on my Github page](https://github.com/thejoester/bbmm/discussions/categories/general).

> If the same setting(s) come up as changed every single session, that is a sign the setting may not belong in your preset. Some settings store data that is transient, changing with world state, for example the World Time or the Combat Tracker data. When a setting keeps alerting every new session, consider removing it from the preset instead of re-saving it each load.

## See Also

[Settings Presets](https://github.com/thejoester/bbmm/wiki/Settings-Presets), [Hidden settings](https://github.com/thejoester/bbmm/wiki/Hidden-settings), [Inclusion / Exclusion Manager](https://github.com/thejoester/bbmm/wiki/Inclusion-%5C-Exclusion-Manager)
