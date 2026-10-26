Страница `about:myfox` из [MyFox tweaks](https://github.com/CustomFF/myfox-tweaks) управляет MyFox,
запуская его команды.

## myfox.json

`<каталог установки>/myfox.json`:

```json
{
    "launcher": "/home/user/.local/share/myfox/bin/myfox",
    "version": "1.1.20",
    "features": ["command", "command-backup", "profiles"]
}
```

| Поле | Значение |
|---|---|
| `launcher` | путь к команде `myfox` |
| `version` | версия установленного MyFox |
| `features` | поддерживаемые возможности; проверять их, а не номер версии |

| Возможность | Что означает |
|---|---|
| `command` | `myfox command [on\|off] --json` |
| `command-backup` | поле `backup` и флаг `--keep-backup` |
| `profiles` | `myfox profile list --json` и `myfox profile apply <ID> --json` |

Файл обновляется при установке, переустановке и каждом `myfox refresh`. Если твики установлены без
MyFox, файла нет.

## myfox command --json

```bash
myfox command --json
myfox command on --json
myfox command off --json
myfox command off --keep-backup --json
```

Ничего не спрашивает. Печатает одну строку JSON, код выхода 0:

| Поле | Значение |
|---|---|
| `on` | включена ли команда |
| `link` | путь ссылки (`~/.local/bin/firefox`) |
| `target` | куда она ведёт (`<каталог установки>/firefox-myfox`) |
| `replaces` | чужой `firefox`, который будет сохранён при включении, или `null` |
| `backup` | путь к `firefox.myfox-backup` или `null` |
| `path` | `ok`, `not_in_path` или `shadowed` |
| `found_first` | при `shadowed` — `firefox`, который найдётся раньше |
| `notes` | предупреждения на языке пользователя |

При ошибке, в том числе если MyFox не установлен: `{"error": "…"}`, код выхода 1.

## myfox profile list --json

```bash
myfox profile list --json        # профили, связанные с MyFox
myfox profile list --all --json  # и профили других Firefox
```

Ничего не спрашивает. Печатает одну строку JSON — массив профилей, код выхода 0:

| Поле | Значение |
|---|---|
| `id` | ID, который принимают команды `myfox profile` |
| `name` | имя в списке профилей Firefox |
| `path` | каталог профиля |
| `store` | `myfox` (каталог профилей Firefox MyFox), `snap` или `flatpak` |
| `owner` | `myfox` (с твиками), `ours` (сделан через `firefox -p` в Firefox MyFox), `unused` (ни разу не открывался) или `foreign` (другого Firefox, только импорт) |
| `tweaks` | есть ли твики |
| `used` | открывает ли его Firefox MyFox по умолчанию |
| `open` | открыт ли он сейчас в каком-то Firefox |
| `created` | создан ли он MyFox |
| `last_used` | когда его последний раз открывал Firefox (UTC, `2026-10-26T18:23:52Z`) или `null` |
| `last_version` | версия Firefox, открывавшего его последним, или `null` |
| `imported_from` | у импортированного — каталог исходного, иначе `null` |

При ошибке: `{"error": "…"}`, код выхода 1.

## myfox profile apply <ID> --json

Применяет твики к профилю, связанному с MyFox. Ничего не спрашивает; профиль не должен быть открыт.
Печатает `{"ok": true, "id": "…"}`, код выхода 0, или `{"error": "…"}`, код выхода 1.

Переключение, создание, импорт и удаление профилей меняют список профилей Firefox, который Firefox
MyFox перезаписывает при выходе: они выполняются только при закрытом Firefox (см. [Профили](Профили)).
