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

The same is the "Update MyFox" item in the shortcut's context menu; on Windows, Start menu > MyFox >
Update MyFox.

The dialog shows "current → new" for each component and the list of changes. The full list of
changes is on the `about:myfox#changelog` page in Firefox.

## Restart

Updated tweaks, themes and bookmarklet styling apply after Firefox restarts. If Firefox is running and
the update needs a restart, the update dialog has a "Restart Firefox to apply the update" checkbox (on
by default; with `-y`, the restart happens). Windows and tabs are restored.

Since MyFox 1.8.1 the checkbox isn't shown if only MyFox itself is updated or the new tweaks apply
without a restart. If you put a restart off, the next update offers it again, whatever it brings.

To restart by hand: the "Restart" item in the shortcut's menu or `myfox browser --myfox-restart`.

## Tweaks version

The tweaks are made for the current Firefox beta and checked on the stable release before it: tweaks
161.x are for Firefox 161 beta and 160. If your Firefox is older and the newest tweaks misbehave on
it, go back to the ones made for it (MyFox 1.5.0 or newer):

```bash
myfox tweaks                     # the installed tweaks version, whether it is pinned, the Firefox version
myfox tweaks versions            # one line per Firefox version; --all: every version
myfox tweaks use 159             # the newest tweaks for Firefox 159
myfox tweaks use 159.4           # exactly this version
myfox tweaks use latest          # back to the newest
```

`myfox tweaks versions` marks the line that fits your Firefox. Versions from 159.0 on are offered.
A version chosen with `use` is pinned: `myfox refresh` doesn't update the tweaks and says they are
pinned. `use latest` installs the newest and removes the pin. Fixes don't go into older tweaks
versions, so a Firefox version means its newest tweaks. The dialog warns when the chosen tweaks are
made for a much newer or an older Firefox, but doesn't refuse.

Firefox keeps updating itself: once it has caught up, go back with `myfox tweaks use latest`.
