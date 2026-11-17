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

Profiles are in `~/.mozilla/firefox` or `~/.config/mozilla/firefox`. A profile MyFox creates is
`myfox-N`; there can be several [MyFox profiles](Profiles).

| File | Purpose |
|---|---|
| `.myfox` | the tweaks apply only in a profile with this marker |
| `.myfox-created` | the profile was created by MyFox |
| `.myfox-import` | the profile is a copy of another Firefox's profile: which one, and what happened to its account |
| `chrome/` | the tweaks' styles and the bookmarklet styling |
| `user.js` | the chosen theme |
| `extensions/` | the themes and the KDE Plasma integration add-on |

In the original of a profile imported with the account moved: `signedInUser.json.myfox-backup` and
`prefs.js.myfox-backup`, the account as it was (see [Uninstalling](Uninstalling)).

## Windows

| Path | Contents |
|---|---|
| `%LOCALAPPDATA%\myfox\python\` | the Python MyFox runs on |
| `%LOCALAPPDATA%\myfox\myfox\` | MyFox |
| `%LOCALAPPDATA%\myfox\tweaks\` | the downloaded tweaks release |
| `%LOCALAPPDATA%\myfox\dearpygui\` | the GUI library (x64) |
| `%LOCALAPPDATA%\myfox\firefox\` | Firefox (the default folder) |
| `%LOCALAPPDATA%\myfox\bin\myfox.cmd` | the `myfox` command; `bin\` is on the user's PATH |
| `%LOCALAPPDATA%\myfox\bin\myfoxw.pyw` | MyFox without a console window (Start menu, about:myfox) |
| `%LOCALAPPDATA%\myfox\bin\firefox.cmd` | the [firefox command](The-firefox-shell-command), if on |
| `%LOCALAPPDATA%\myfox\state\state.json` | the install parameters and component versions |
| `%APPDATA%\Microsoft\Windows\Start Menu\Programs\MyFox\` | the Start menu shortcuts |
| `%APPDATA%\Mozilla\Firefox\` | the profiles, as for any Firefox |

In the registry, all under HKEY_CURRENT_USER: `Environment\Path` (MyFox's `bin`),
`Software\Microsoft\Windows\CurrentVersion\Uninstall\MyFox` (Settings > Apps), and with the
firefox command on, `Software\Microsoft\Windows\CurrentVersion\App Paths\firefox.exe`
(`Software\CustomFF\MyFox\AppPathsBackup`: a previous entry of yours it replaced).
