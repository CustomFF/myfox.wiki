| Command | Action |
|---|---|
| `myfox browser [args]` | start Firefox; the arguments go to Firefox |
| `myfox browser --myfox-restart` | restart Firefox, restoring windows and tabs; if it isn't running, start it |
| `myfox refresh [--force]` | [update](Updating) the tweaks, the themes, the bookmarklet styling and MyFox |
| `myfox reinstall [--beta] [--restart]` | download Firefox again and re-apply the tweaks; [switch to beta](#switching-to-beta) |
| `myfox uninstall [--remove-profile] [--no-restore-sync]` | [uninstall](Uninstalling) MyFox |
| `myfox command [on\|off] [--keep-backup] [--json]` | the [firefox shell command](The-firefox-shell-command) |
| `myfox profile list\|new\|import\|apply\|use\|remove` | [profiles](Profiles): list, create, import, apply the tweaks, switch, delete |
| `myfox tweaks [versions\|use <version>]` | the [tweaks version](Updating#tweaks-version): show, list, choose |
| `myfox completion bash\|zsh\|fish` | print the [completion](#completion) script |
| `myfox help` | the list of commands |
| `myfox --version` | the MyFox version |

## Common flags

For `refresh`, `reinstall`, `uninstall`, `command`, `profile` (except `list`); `tweaks use` takes only `-y`:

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

`reinstall` and `uninstall` don't run while Firefox is running (`reinstall` can [close it itself](#reinstalling)); for `profile`, see
[Profiles](Profiles#restrictions).

## Completion

Linux only. Tab completes `myfox`'s commands (with their descriptions in zsh and fish), flags and their values,
and profile IDs for `myfox profile …`. MyFox 1.3.0 or newer sets it up itself, and an older install
gets it with `myfox refresh`; it takes effect in a new shell:

| Shell | Where |
|---|---|
| bash | `~/.local/share/bash-completion/completions/myfox` (needs the bash-completion package, which most distributions have) |
| fish | `~/.local/share/fish/vendor_completions.d/myfox.fish` |
| zsh | `_myfox` in the first folder of your own in `$fpath`: in the home folder, writable, not in a plugin manager's git checkout (such as `~/.zsh/completions`) |

zsh has no such folder by default. Without one, the install says so, and it is set up by hand: add
to `~/.zshrc`, after `compinit`,

```sh
eval "$(myfox completion zsh)"
```

or save the output of `myfox completion zsh` as `_myfox` in a folder of `$fpath`.
`myfox completion --help` describes this for every shell. A file of the same name that isn't
MyFox's is left alone. `myfox uninstall` removes the scripts it put there.

## Reinstalling

`myfox reinstall` replaces Firefox only once the new copy is fully downloaded, and applies the
tweaks again. The profile is not changed. Until the replacement the reinstall can be cancelled
(Cancel, Esc, closing the window, Ctrl+C with `-y`); the current Firefox then stays.

With Firefox running, tick «Close Firefox for the reinstall and start it again afterwards», or run
`myfox reinstall --restart` (MyFox 1.7.7 or newer, tweaks 160.2 or newer). Firefox stays open while the new copy
downloads, closes just before the replacement and starts again at the end with its windows and tabs,
also if the reinstall fails. If Firefox asks something on closing (unsent form, running downloads)
and isn't closed within a minute, nothing is changed.

### Switching to beta

A stable Firefox can be switched to Firefox Beta (MyFox 1.7.6 or newer): tick «Switch to Firefox
Beta» in the reinstall window, or run `myfox reinstall --beta`. Firefox Beta is downloaded into the
same folder; from then on it updates itself on the beta channel. The profile, the default browser
and the file associations stay; the menu entry is named «Firefox Beta».

There is no way back to stable: the beta is the newer Firefox, and once it has run the profile, the
older stable one refuses to open it.
