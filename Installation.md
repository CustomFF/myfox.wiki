## Requirements

Linux:

- x86_64 or aarch64
- Python 3.8 or newer
- curl
- for the graphical mode, a graphical session

Windows (MyFox 1.6.0 or newer):

- Windows 10 or 11, x64 or ARM64; the graphical mode only on x64
- nothing else: MyFox brings its own Python

No root or administrator rights are needed.

## Running

Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/CustomFF/myfox/master/get.sh | sh
```

Flags go after `sh -s --`:

```bash
curl -fsSL https://raw.githubusercontent.com/CustomFF/myfox/master/get.sh | sh -s -- --gui
```

Windows, in PowerShell (not as administrator):

```powershell
irm https://raw.githubusercontent.com/CustomFF/myfox/master/get.ps1 | iex
```

With flags:

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/CustomFF/myfox/master/get.ps1))) --gui
```

Saving get.ps1 and running the file doesn't work on a Windows with default settings (scripts are
not allowed to run there); `irm … | iex` is not affected.

## Modes

| Mode | How to enable | Behavior |
|---|---|---|
| Terminal (TUI) | the default | the form in a text interface |
| Window (GUI) | `--gui` | the form in a graphical window |
| Automatic | `-y` | install with the defaults, no questions |

Without a terminal (from a script, from cron) and without `-y`, nothing is installed: the
parameters and the command with `-y` are printed, exit code 1.

## Flags

| Flag | Action |
|---|---|
| `--gui` | the form in a graphical window |
| `-y`, `--yes` | no questions, the defaults |
| `--firefox-command` | turn on the [firefox shell command](The-firefox-shell-command) |
| `--no-doh` | keep the tweaks from turning on DNS over HTTPS in the new profile |
| `--import <ID\|name\|folder>` | copy another Firefox's profile into the new MyFox profile (see [Profiles](Profiles)) |
| `--sync none\|copy\|move` | with `--import`: the Firefox account stays in the original (default), is copied, or moves into the copy |
| `--allow-downgrade` | with `--import`: go on with a profile a newer Firefox last opened, at your own risk |
| `--dry-run` | show the form and the install stages without installing anything |

## Install parameters

| Field | Default | Note |
|---|---|---|
| Folder | `~/.local/share/myfox/firefox`; Windows: `%LOCALAPPDATA%\myfox\firefox` | |
| Profile | new | a profile related to MyFox, used as it is; «Import: …» another Firefox's profile; «Import from a folder…» |
| Sync | leave in the old profile | only when importing a profile signed in to a Firefox account |
| Channel | stable | stable or beta; stable can later [switch to beta](Commands#switching-to-beta) |
| MyFox tweaks | yes | |
| Theme | dark | dark or light; only with the tweaks |
| DNS over HTTPS | yes | the tweaks turn it on (Cloudflare) at the profile's first start; only with the tweaks |
| Firefox language | from `$LANG`; Windows: the display language | |
| Shell command | no | |

## What gets installed

1. Firefox, into the chosen folder.
2. The profile: the chosen one or a new `myfox-N`; when importing, a copy of the other Firefox's profile.
3. With the tweaks on:
   - the tweaks;
   - the themes, dark and light;
   - the bookmarklet styling from [ddblm](https://github.com/CustomFF/ddblm);
   - in a KDE Plasma session, the Plasma integration add-on; if the system has no
     `plasma-browser-integration` package, the command to install it is printed at the end.
4. The `myfox` command in `~/.local/bin` (the directory must be in `PATH`).
5. The "Firefox" shortcut in the application menu.
6. The `firefox` shell command, if chosen.

The tweaks apply only in the MyFox profile. A system-wide Firefox is not affected.

## On Windows

1. `get.ps1` puts python.org's embeddable Python (a fixed version, checked by its checksum) into
   `%LOCALAPPDATA%\myfox\python` and starts the install with it. Nothing is installed system-wide.
2. Firefox comes from Mozilla's full installer, unpacked without installing (`/ExtractDir`), into
   the chosen folder. It updates itself there.
3. The `myfox` command: `%LOCALAPPDATA%\myfox\bin` goes onto your user's PATH (a terminal opened
   after the install sees it).
4. Instead of the shortcut: a MyFox folder in the Start menu with Firefox, Firefox Private
   Browsing and Update MyFox, and MyFox in Settings > Apps (that's where it's uninstalled).
5. The [firefox command](The-firefox-shell-command), if chosen, also answers Win+R.

The KDE Plasma add-on and the shell completion scripts are Linux's.

## Cancelling

The install can be stopped at any point: the Cancel button, Esc or Ctrl+C in the terminal, closing
the window in the graphical mode, Ctrl+C in the automatic mode, closing the terminal. Everything
the install has created is removed; what existed before it stays.

While the network doesn't answer, the progress line shows for how many seconds. After 20 seconds
without an answer the install stops with an error and removes what it has created.

## Running it again

If MyFox is already installed, `get.sh`:

- with a command (`… | sh -s -- refresh`), passes it to the installed `myfox`;
- without one, offers to check for updates.

## Installing from a clone

```bash
git clone https://github.com/CustomFF/myfox.git && cd myfox
make install                     # the form in the terminal
make install gui                 # the form in a window
MYFOX_INSTALL=AUTO make install  # no questions
```

`make refresh`, `make reinstall`, `make uninstall` (with an optional `gui`) call the installed
`myfox` command.
