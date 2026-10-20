Страница `about:myfox` из [MyFox tweaks](https://github.com/CustomFF/myfox-tweaks) управляет MyFox,
запуская его команды.

## myfox.json

`<каталог установки>/myfox.json`:

```json
{
    "launcher": "/home/user/.local/share/myfox/bin/myfox",
    "version": "1.1.20",
    "features": ["command", "command-backup"]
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
