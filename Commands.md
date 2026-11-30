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
| `myfox help [command]` | the list of commands; with a command, its flags |
| `myfox help --online [command]` | the [detailed help](#help) |
| `myfox --version` | the MyFox version |

## Starting Firefox

Everything after `myfox browser` goes to Firefox as it is:

```bash
myfox browser                              # start Firefox, or open a window in the running one
myfox browser https://example.org          # open an address
myfox browser --private-window             # a private window
myfox browser --myfox-restart              # restart, restoring windows and tabs
```

## Examples

```bash
# Updating
myfox refresh --check                      # what an update would bring; installs nothing
myfox refresh                              # update, after a confirmation
myfox refresh -y                           # update without questions

# Reinstalling Firefox
myfox reinstall --restart                  # close the running Firefox and start it again afterwards
myfox reinstall --beta                     # switch from stable to beta

# Profiles
myfox profile list --all                   # every profile, other Firefoxes' ones too
myfox profile new --name Work --open       # a new profile, opened in a window of its own
myfox profile import                       # import one, choosing it from a list

# The tweaks version
myfox tweaks versions                      # which versions there are
myfox tweaks use latest                    # back to the newest

# The firefox command
myfox command on                           # `firefox` in the shell starts MyFox's Firefox
myfox command off                          # no longer

# Uninstalling
myfox uninstall                            # the profile stays
myfox uninstall --remove-profile           # together with the profile

# Completion by hand
myfox completion fish > ~/.config/fish/completions/myfox.fish

# The same in a window
myfox refresh --gui
myfox profile import --gui
```

## Help

`myfox help` is the short help, with no network needed. `myfox help --online` (MyFox 1.8.0 or newer)
shows this page in the terminal, and with a command, the page about it. It is in Russian if the
system's language is Russian, else in English.

```bash
myfox help reinstall                       # the command's flags
myfox help --online                        # this page
myfox help --online profile                # about profiles
myfox help --online tweaks > tweaks.txt    # into a file, without colors
```

A page longer than the screen opens in `less` (or `$PAGER`); on Windows it is shown a screen at a
time. Without a connection, the short help is printed.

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

```bash
myfox reinstall                    # with Firefox closed
myfox reinstall --restart          # close Firefox for it and start it again afterwards
myfox reinstall --beta --restart   # the same, switching to Firefox Beta
```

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
