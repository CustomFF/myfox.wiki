Страница `about:myfox` из [MyFox tweaks](https://github.com/CustomFF/myfox-tweaks) управляет MyFox,
запуская его команды.

## myfox.json

`<каталог установки>/myfox.json`:

```json
{
    "launcher": "/home/user/.local/share/myfox/bin/myfox",
    "version": "1.1.20",
    "features": ["command", "command-backup", "profiles", "update", "profiles-import", "update-check", "profiles-remove", "profiles-new", "profiles-rename"]
}
```

| Поле | Значение |
|---|---|
| `launcher` | путь к команде `myfox` (Windows: `pythonw.exe`, см. `launch`) |
| `launch` | только Windows: `[pythonw.exe, myfoxw.pyw]` – программа и первый аргумент, которыми запускать MyFox. Там использовать его вместо `launcher`. С MyFox 1.6.0 |
| `version` | версия установленного MyFox |
| `features` | поддерживаемые возможности; проверять их, а не номер версии |

| Возможность | Что означает |
|---|---|
| `command` | `myfox command [on\|off] --json` |
| `command-backup` | поле `backup` и флаг `--keep-backup` |
| `profiles` | `myfox profile list --json` и `myfox profile apply <ID> --json` |
| `update` | `myfox refresh --json` |
| `profiles-import` | `myfox profile import … --relaunch` и `myfox profile use <ID> --relaunch` |
| `update-check` | `myfox refresh --check --json` и `<install>/myfox-updates.json` |
| `profiles-remove` | `myfox profile remove <ID> -y` при открытом Firefox MyFox |
| `profiles-new` | `myfox profile new [--name ИМЯ] [--open] -y` и `myfox profile import …` без `--use` при открытом Firefox MyFox; `new --use --relaunch`. С MyFox 1.4.0 |
| `profiles-rename` | `myfox profile rename <ID> <ИМЯ> --json`. С MyFox 1.4.0 |

Файл обновляется при установке, переустановке и каждом `myfox refresh`. Если твики установлены без
MyFox, файла нет.

## Безопасность

Страница – часть браузера (`about:` с системным principal), а не сайт: сайты не могут открыть её
ссылкой, встроить или управлять ею. Она запускает MyFox с аргументами, которые могут прийти извне
(имена профилей, папки), поэтому:

- запускается только `launch` (или `launcher`) из `myfox.json`, который записал MyFox, а аргументы
  передаются программе списком, никогда через оболочку;
- в Windows – никогда не bat-файл: `cmd.exe` прочитал бы кавычку и `&` в аргументе как команды
  (профиль с именем `x"&calc&"` запустил бы программу). Поэтому `launch` и `pythonw`, которые берут
  аргументы как есть; `launcher` там тоже `pythonw.exe`, а он без скрипта ничего не делает;
- кнопки срабатывают только по настоящему нажатию.

Подменить файлы MyFox можно, только имея запись в домашний каталог пользователя, а это уже позволяет
что угодно от его имени (Firefox, в котором открыта страница, лежит там же): от этого MyFox не
защищает и не обещает защищать.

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
| `found_first` | при `shadowed` – `firefox`, который найдётся раньше |
| `notes` | предупреждения на языке пользователя |

При ошибке, в том числе если MyFox не установлен: `{"error": "…"}`, код выхода 1.

## myfox profile list --json

```bash
myfox profile list --json        # профили, связанные с MyFox
myfox profile list --all --json  # и профили других Firefox
```

Ничего не спрашивает. Печатает одну строку JSON – массив профилей, код выхода 0:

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
| `imported_from` | у импортированного – каталог исходного, иначе `null` |
| `moved` | перенесён ли профиль (`--move`): тогда `imported_from` уже нет |
| `placeholder` | `true` у пустой заготовки (только с `--all`): не профиль, делать с ней нечего. С MyFox 1.3.4 |
| `restore_sync` | каталог, куда `myfox profile remove` вернёт аккаунт Firefox (импорт перенёс его в эту копию), иначе `null`; `--no-restore-sync` оставляет его в копии. С MyFox 1.3.2 |
| `account` | есть ли в нём вход в аккаунт Firefox |

При ошибке: `{"error": "…"}`, код выхода 1.

## myfox profile apply <ID> --json

Применяет твики к профилю, связанному с MyFox. Ничего не спрашивает; профиль не должен быть открыт.
Печатает `{"ok": true, "id": "…"}`, код выхода 0, или `{"error": "…"}`, код выхода 1.

Смена профиля, который открывает Firefox MyFox, меняет список профилей Firefox, а запущенный Firefox
его перезаписывает: она выполняется только при закрытом Firefox (`--relaunch`, ниже). С `profiles-new`
создание, импорт (без `--use`), переименование и удаление остальных профилей работают при открытом
(см. [Профили](Профили)).

## Создание профиля со страницы

`profiles-new` в `features`. Без окна и без вопросов:

```bash
myfox profile new [--name ИМЯ] [--open] -y            # рядом с открытым Firefox; --open – в отдельном окне
myfox profile new [--name ИМЯ] --use --relaunch --gui   # его MyFox будет открывать
myfox profile import <ID> … -y                        # без --use – --relaunch не нужен
```

Код 0 – готово; 1 – нет, причина в stderr.

## Переименование профиля со страницы

`profiles-rename` в `features`. Только профили, созданные MyFox (`created` в списке), при открытом Firefox:

```bash
myfox profile rename <ID> <ИМЯ> --json
```

Печатает `{"ok": true, "id": "…", "name": "…"}`, код 0, или `{"error": "…"}`, код 1.

## Удаление профиля со страницы

`profiles-remove` в `features`. Страница сама спрашивает подтверждение и запускает

```bash
myfox profile remove <ID> -y [--no-restore-sync]
```

Без окна и без вопросов; Firefox MyFox может оставаться открытым, закрыт должен быть только
удаляемый профиль. Код 0 – удалён. Код 1 – не удалён, причина в stderr (профиль открыт, он
открывается по умолчанию, его создал не MyFox, или открыт исходный профиль, куда возвращается
перенесённый аккаунт; последнее снимается `--no-restore-sync`).

## Импорт и переключение профилей со страницы

`profiles-import` в `features`. Всё выбирается на странице; страница запускает команду отдельным
процессом и больше ничего не делает:

```bash
myfox profile import <ID> [--move | --sync none|copy|move] [--name ИМЯ] [--use | --open] [--allow-downgrade] --relaunch --gui
myfox profile use <ID> --relaunch --gui
```

`--relaunch`: без вопросов, окно MyFox только показывает ход. MyFox закрывает все открытые профили
MyFox (`firefox-myfox --profile <папка> --myfox-quit`, сессия сохраняется), ждёт до 60 с, выполняет
работу и запускает их снова – и после ошибки или отмены (тогда всё как было). При успехе окно
закрывается само, при ошибке остаётся с сообщением. На страницу ничего не возвращается: результат
виден в следующем `myfox profile list --json`.

Профиль рядом с основным запускается как `firefox-myfox --profile <папка>`, без `--no-remote`: такой
экземпляр не принимает команд, и его нельзя было бы закрыть для импорта.

## myfox refresh --json

Устанавливает доступные обновления: твики (в установку и все профили MyFox), темы, оформление
букмарклетов и сам MyFox; `--force` скачивает всё заново. Firefox обновляется сам, его команда не
трогает. Ничего не спрашивает и работает при открытом Firefox. Печатает одну строку, код выхода 0:

```json
{"ok": true, "updated": [{"track": "tweaks", "from": "159.10", "to": "160.0"}], "restart": true}
```

| Поле | Значение |
|---|---|
| `updated` | что обновилось: `track` – `tweaks`, `themes`, `bookmarklets` или `core`; `from` (`null`, если не было) и `to` – как их показывает MyFox (`160.0`, `1.2.2`; темы и букмарклеты – датой, `2026-10-12 08:16`); пустой, если нового нет |
| `restart` | `true`, если Firefox надо перезапустить: обновилось что-то кроме самого MyFox (это Firefox читает при запуске) или (с 1.8.1) обновилось что угодно, а перезапуск, нужный прошлому обновлению, ещё отложен. `false` (с 1.8.1) и для твиков, у которых у каждой версии новее установленной в `changelog.json` стоит `"restart": false`; с `--force` твикам перезапуск нужен всегда. MyFox Firefox не перезапускает |

При ошибке: `{"error": "…"}`, код выхода 1.

Что нового – в `https://github.com/CustomFF/myfox/releases/latest/download/changelog.json` (MyFox)
и `https://github.com/CustomFF/myfox-tweaks/releases/latest/download/changelog.json` (твики).

## myfox refresh --check --json

Говорит, что принесло бы обновление, ничего не устанавливая; нужен `update-check` в `features`.
Печатает одну строку, код выхода 0:

```json
{"checked": "2026-10-28T13:46:36Z", "updates": [{"track": "core", "from": "1.2.3", "to": "1.2.4", "changes": ["…"]}]}
```

| Поле | Значение |
|---|---|
| `checked` | когда, в UTC |
| `updates` | что нового: `track`, `from` и `to` – как в `refresh --json`; `changes` – строки списка изменений между ними (может быть пустым) |

Тот же ответ хранится в `<install>/myfox-updates.json` (рядом с `myfox.json`), чтобы страница могла
показать его снова без сети. `myfox refresh` убирает из него то, что установил. Запись о том, что
уже установлено другим путём, может остаться: сравнивайте `to` с установленной версией. При ошибке:
`{"error": "…"}`, код выхода 1, сохранённая проверка остаётся.
