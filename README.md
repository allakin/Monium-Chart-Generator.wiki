# Wiki — как опубликовать на GitHub

Эта папка содержит готовые markdown-страницы для GitHub Wiki репозитория.

## Как залить на GitHub Wiki

GitHub Wiki — отдельный git-репозиторий. Чтобы добавить эти страницы:

### Вариант 1. Скопировать через UI GitHub (быстро для небольшого числа страниц)

1. Открой https://github.com/allakin/Monium-Chart-Generator/wiki
2. Жми **Create the first page** (или **New Page** для каждой следующей).
3. **Title** = название файла без `.md`, например `Home`, `Chart-Line`, `Legend`.
4. Скопируй содержимое соответствующего `.md` файла из этой папки в редактор.
5. **Save Page**.
6. Повтори для каждого файла.

### Вариант 2. Клонировать wiki-репо и запушить (правильный путь)

```bash
# 1. Клонируй wiki-репо (отдельный от основного)
git clone https://github.com/allakin/Monium-Chart-Generator.wiki.git
cd Monium-Chart-Generator.wiki

# 2. Скопируй все .md файлы из wiki/
cp "../Monium Chart Generator/wiki/"*.md .

# 3. Commit и push
git add .
git commit -m "Add full plugin documentation"
git push origin master
```

После push страницы появятся в Wiki репозитория автоматически.

## Список страниц

| Файл | Назначение |
|---|---|
| `Home.md` | Главная страница вики |
| `_Sidebar.md` | Боковая навигация (стандартное имя для GitHub Wiki) |
| `Installation.md` | Как поставить плагин в Figma |
| `Chart-Line.md` | Документация Chart Line |
| `Chart-Area.md` | Документация Chart Area |
| `Chart-Bar.md` | Документация Chart Bar |
| `Chart-Pie.md` | Документация Chart Pie |
| `Monium-All-Charts-Generator.md` | Документация объединённого плагина |
| `Whats-New.md` | Что нового по версиям — для пользователей |
| `Axis-Values-and-Units.md` | Значения осей, большие числа (`100 000`, `k`/`kk`), Y и X unit |
| `Series-Colors.md` | Пикер цветов серий |
| `Legend.md` | Подробно про легенду |
| `Copy-Paste.md` | Подробно про точное копирование |
| `Get-values-from-chart.md` | Редактирование существующих графиков |
| `Events.md` | Полоски top/bottom event |
| `Styling.md` | Справочник по стилям |
| `Tips-and-Tricks.md` | Типовые сценарии |
| `Troubleshooting.md` | Частые проблемы и решения |
| `For-Developers.md` | Гайд для разработчиков |

## Соглашения

- Имена файлов = заголовки страниц в wiki (с `-` вместо пробелов).
- Внутренние ссылки используют `[[Имя-Страницы]]` (без `.md`) — GitHub Wiki понимает этот синтаксис.
- `_Sidebar.md` — специальное имя, GitHub Wiki показывает его как боковую панель навигации.
- При редактировании на GitHub можно ставить markdown как в обычных файлах.

## Обновление wiki после изменений в коде

1. Поправь нужный `.md` файл в этой папке.
2. Если у тебя клонирован wiki-репо отдельно — скопируй и `git push` туда.
3. Если правишь через UI на GitHub — скопируй вручную.

Желательно держать `wiki/` в этом репозитории как **источник истины**, а GitHub Wiki — как зеркало для удобного просмотра.
