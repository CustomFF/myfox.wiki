| Path | Contents |
|---|---|
| `~/.local/share/myfox/myfox/` | MyFox |
| `~/.local/share/myfox/tweaks/` | the downloaded tweaks release |
| `~/.local/share/myfox/dearpygui/` | the GUI library |
| `~/.local/share/myfox/firefox/` | Firefox (the default folder) |
| `~/.local/bin/myfox` | the `myfox` command |
| `~/.local/bin/firefox` | the [firefox shell command](The-firefox-shell-command), if on |
| `~/.local/bin/firefox.myfox-backup` | the previous `firefox` the command replaced |
| `~/.local/share/applications/firefox-myfox.desktop` | the "Firefox" shortcut |
| `~/.local/state/myfox/state.json` | the install parameters and component versions |

## The install folder

| File | Purpose |
|---|---|
| `firefox-myfox` | starts Firefox; the shortcut, `myfox browser` and the `firefox` shell command call it |
| `myfox.json` | information for the tweaks, see [Integration with about:myfox](Integration-with-about-myfox) |
| `defaults/pref/autoconfig.js`, `myfox.cfg`, `myfox/*.js` | the tweaks |

## The profile

Profiles are in `~/.mozilla/firefox` or `~/.config/mozilla/firefox`. The MyFox profile is `myfox-N`.

| File | Purpose |
|---|---|
| `.myfox` | the tweaks apply only in a profile with this marker |
| `.myfox-created` | the profile was created by MyFox |
| `chrome/` | the tweaks' styles and the bookmarklet styling |
| `user.js` | the chosen theme |
| `extensions/` | the themes and the KDE Plasma integration add-on |
