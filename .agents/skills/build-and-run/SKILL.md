---
name: build-and-run
description: Generate the BarBoss project, build Debug, run it, and check menu bar hiding, the hotkey, and Settings. Use after any change in BarBoss/ or BarBossVisibilityAgent/.
---

# Build and run BarBoss

## Steps

1. Regenerate if `project.yml` changed: `xcodegen generate`.
2. Build and run.
   Run: `./script/build_and_run.sh`
   Check: the app starts and its icon and separator appear in the menu bar.
3. Check the changed behavior: click to toggle, `⌘⇧B`, hover reveal, auto-hide timer, right-click menu, Settings tabs.
4. Name the macOS version you tested (`sw_vers -productVersion`). The other mode (27 vs 14–26) is not tested unless the user checks it.
5. Report.

## Error recovery

| Problem | Fix |
| --- | --- |
| Icon missing after launch | The menu bar is full or the item is hidden by macOS. Ask the user to check System Settings → Menu Bar. |
| Hiding does nothing | The visibility agent did not start. Check the agent target built and is embedded. |
| Old app still runs | Quit it: `osascript -e 'tell application id "com.barboss.app" to quit'`, then rerun. |
