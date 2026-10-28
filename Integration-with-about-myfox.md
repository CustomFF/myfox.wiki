The `about:myfox` page of [MyFox tweaks](https://github.com/CustomFF/myfox-tweaks) controls MyFox by
running its commands.

## myfox.json

`<install folder>/myfox.json`:

```json
{
    "launcher": "/home/user/.local/share/myfox/bin/myfox",
    "version": "1.1.20",
    "features": ["command", "command-backup", "profiles", "update", "profiles-import"]
}
```

| Field | Value |
|---|---|
| `launcher` | the path to the `myfox` command |
| `version` | the installed MyFox version |
| `features` | the supported capabilities; check these, not the version number |

| Capability | Meaning |
|---|---|
| `command` | `myfox command [on\|off] --json` |
| `command-backup` | the `backup` field and the `--keep-backup` flag |
| `profiles` | `myfox profile list --json` and `myfox profile apply <ID> --json` |
| `update` | `myfox refresh --json` |
| `profiles-import` | `myfox profile import … --relaunch` and `myfox profile use <ID> --relaunch` |

The file is updated on install, reinstall and every `myfox refresh`. If the tweaks were installed
without MyFox, there is no such file.

## myfox command --json

```bash
myfox command --json
myfox command on --json
myfox command off --json
myfox command off --keep-backup --json
```

Asks nothing. Prints one line of JSON, exit code 0:

| Field | Value |
|---|---|
| `on` | whether the command is on |
| `link` | the link's path (`~/.local/bin/firefox`) |
| `target` | where it points (`<install folder>/firefox-myfox`) |
| `replaces` | a foreign `firefox` that will be kept on turning it on, or `null` |
| `backup` | the path to `firefox.myfox-backup`, or `null` |
| `path` | `ok`, `not_in_path` or `shadowed` |
| `found_first` | with `shadowed`, the `firefox` found first |
| `notes` | warnings in the user's language |

On an error, including when MyFox is not installed: `{"error": "…"}`, exit code 1.

## myfox profile list --json

```bash
myfox profile list --json        # profiles related to MyFox
myfox profile list --all --json  # also other Firefoxes' ones
```

Asks nothing. Prints one line of JSON, an array of profiles, exit code 0:

| Field | Value |
|---|---|
| `id` | the ID the `myfox profile` commands take |
| `name` | the name in Firefox's profile list |
| `path` | the profile's folder |
| `store` | `myfox` (the profile folder MyFox's Firefox uses), `snap` or `flatpak` |
| `owner` | `myfox` (has the tweaks), `ours` (made with `firefox -p` in MyFox's Firefox), `unused` (never opened) or `foreign` (another Firefox's, can only be imported) |
| `tweaks` | whether it has the tweaks |
| `used` | whether MyFox's Firefox opens it by default |
| `open` | whether a Firefox has it open now |
| `created` | whether MyFox created it |
| `last_used` | when a Firefox last opened it (UTC, `2026-10-26T18:23:52Z`), or `null` |
| `last_version` | the Firefox version that last opened it, or `null` |
| `imported_from` | the original's folder for an imported profile, or `null` |
| `moved` | whether the profile was moved (`--move`): `imported_from` is gone then |
| `account` | whether it is signed in to a Firefox account |

On an error: `{"error": "…"}`, exit code 1.

## myfox profile apply <ID> --json

Applies the tweaks to a profile related to MyFox. Asks nothing; the profile must not be open.
Prints `{"ok": true, "id": "…"}`, exit code 0, or `{"error": "…"}`, exit code 1.

Switching, creating, importing and deleting profiles change Firefox's profile list, which MyFox's
Firefox rewrites when it exits: they only run with it closed (see [Profiles](Profiles)).

## Importing and switching profiles from the page

`profiles-import` in `features`. Everything is chosen on the page; the page starts the command,
detached, and does nothing more:

```bash
myfox profile import <ID> [--move | --sync none|copy|move] [--name NAME] [--use | --open] [--allow-downgrade] --relaunch --gui
myfox profile use <ID> --relaunch --gui
```

`--relaunch`: no questions; MyFox's window only shows the progress. MyFox closes every open MyFox
profile (`firefox-myfox --profile <folder> --myfox-quit`, the session is kept), waits up to 60 s,
does the work and starts them again, also after an error or a cancel (then all is as it was). On
success the window closes itself; on an error it stays with the message. Nothing comes back to the
page: the next `myfox profile list --json` shows the result.

A profile opened beside the default one is started as `firefox-myfox --profile <folder>`, without
`--no-remote`: such an instance takes no commands and couldn't be closed for an import.

## myfox refresh --json

Installs the available updates: the tweaks (into the install and every MyFox profile), the themes,
the bookmarklet styling and MyFox itself; `--force` downloads everything again. Firefox updates
itself and is not touched. Asks nothing and runs with Firefox open. Prints one line, exit code 0:

```json
{"ok": true, "updated": [{"track": "tweaks", "from": "159.10", "to": "160.0"}], "restart": true}
```

| Field | Value |
|---|---|
| `updated` | what was updated: `track` is `tweaks`, `themes`, `bookmarklets` or `core`; `from` (`null` if there was none) and `to` as MyFox shows them (`160.0`, `1.2.2`; the themes and bookmarklets as a date, `2026-10-12 08:16`); empty if nothing was new |
| `restart` | `true` if something other than MyFox itself was updated: Firefox reads it when it starts. MyFox doesn't restart Firefox |

On an error: `{"error": "…"}`, exit code 1.

What's new is at `https://github.com/CustomFF/myfox/releases/latest/download/changelog.json` (MyFox)
and `https://github.com/CustomFF/myfox-tweaks/releases/latest/download/changelog.json` (the tweaks).
