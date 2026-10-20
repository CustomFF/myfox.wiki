```bash
myfox uninstall                    # in the terminal
myfox uninstall --gui              # in a window
myfox uninstall --remove-profile   # together with the profile
```

Doesn't run while Firefox is running.

## What is removed

- Firefox;
- the shortcut;
- the `firefox` shell command, if on; the previous `firefox` is put back;
- the `myfox` command;
- `~/.local/share/myfox` and `~/.local/state/myfox`.

## The profile

The profile (bookmarks, history, passwords) stays on disk by default; the next MyFox install offers
it in the "Profile" field.

To delete the profile: the "Also delete the profile" checkbox in the dialog or the
`--remove-profile` flag. Only a profile created by MyFox is deleted.
