| Command | Action |
|---|---|
| `myfox browser [args]` | start Firefox; the arguments go to Firefox |
| `myfox browser --myfox-restart` | restart Firefox, restoring windows and tabs; if it isn't running, start it |
| `myfox refresh [--force]` | [update](Updating) the tweaks, the themes, the bookmarklet styling and MyFox |
| `myfox reinstall` | download Firefox again and re-apply the tweaks |
| `myfox uninstall [--remove-profile] [--no-restore-sync]` | [uninstall](Uninstalling) MyFox |
| `myfox command [on\|off] [--keep-backup] [--json]` | the [firefox shell command](The-firefox-shell-command) |
| `myfox profile list\|new\|import\|apply\|use\|remove` | [profiles](Profiles): list, create, import, apply the tweaks, switch, delete |
| `myfox help` | the list of commands |
| `myfox --version` | the MyFox version |

## Common flags

For `refresh`, `reinstall`, `uninstall`, `command`, `profile` (except `list`):

| Flag | Action |
|---|---|
| `--gui` | the dialog in a graphical window instead of the terminal |
| `-y`, `--yes` | run without confirmation |

## Confirmation

Every command except `browser` and `help` first shows what it is going to do and waits for
confirmation.

Without a terminal (a script, cron) and without `-y`, nothing is done: what would be done is
printed, with the command to run with `-y`; exit code 1.

## Restrictions

`reinstall` and `uninstall` don't run while Firefox is running; for `profile`, see
[Profiles](Profiles#restrictions).

## Reinstalling

`myfox reinstall` replaces Firefox only once the new copy is fully downloaded, and applies the
tweaks again. The profile is not changed. Until the replacement the reinstall can be cancelled
(Cancel, Esc, closing the window, Ctrl+C with `-y`); the current Firefox then stays.
