The `about:myfox` page of [MyFox tweaks](https://github.com/CustomFF/myfox-tweaks) controls MyFox by
running its commands.

## myfox.json

`<install folder>/myfox.json`:

```json
{
    "launcher": "/home/user/.local/share/myfox/bin/myfox",
    "version": "1.1.20",
    "features": ["command", "command-backup"]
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
