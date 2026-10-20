## What is updated

| Component | Source | Updated by |
|---|---|---|
| Firefox | Mozilla | Firefox's built-in updater |
| Tweaks | releases of [CustomFF/myfox-tweaks](https://github.com/CustomFF/myfox-tweaks) | `myfox refresh` |
| Themes | releases of CustomFF/myfox-tweaks | `myfox refresh` |
| Bookmarklet styling | [CustomFF/ddblm](https://github.com/CustomFF/ddblm) | `myfox refresh` |
| MyFox | releases of [CustomFF/myfox](https://github.com/CustomFF/myfox/releases) | `myfox refresh` |

Firefox updates itself, as on Windows and macOS, not through the distribution's package manager.

## myfox refresh

```bash
myfox refresh            # in the terminal
myfox refresh --gui      # in a window
myfox refresh -y         # without confirmation
myfox refresh --force    # reinstall every component, even with no new versions
```

The same is the "Update MyFox" item in the shortcut's context menu.

The dialog shows "current → new" for each component and the list of changes. The full list of
changes is on the `about:myfox#changelog` page in Firefox.

## Restart

Updated tweaks apply after Firefox restarts. If Firefox is running, the update dialog has a
"Restart Firefox to apply the update" checkbox (on by default; with `-y`, the restart happens).
Windows and tabs are restored.

To restart by hand: the "Restart" item in the shortcut's menu or `myfox browser --myfox-restart`.
