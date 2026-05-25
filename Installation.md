# Установка плагинов

Плагины существуют как локальные `manifest.json` + `code.js` + `ui.html` в этом репозитории. В Figma их можно подключить через **Plugins → Development → Import plugin from manifest**.

## Шаг 1. Скачать репозиторий

```bash
git clone https://github.com/allakin/Monium-Chart-Generator.git
```

Или скачать ZIP с GitHub и распаковать в любую папку (например, `~/Desktop/Monium-Chart-Generator/`).

## Шаг 2. Импортировать плагин в Figma

1. Открой **Figma** (десктоп-приложение, не браузер).
2. В верхнем меню: **Plugins → Development → Import plugin from manifest…**
3. В диалоге выбора файла найди один из плагинов в репозитории:
   - `Chart Line/manifest.json`
   - `Chart Area/manifest.json`
   - `Chart Bar/manifest.json`
   - `Chart Pie/manifest.json`
   - `Monium all charts generator/manifest.json` *(рекомендуется — содержит все типы)*
4. Жми **Open**.

Плагин появится в списке: **Plugins → Development → Имя плагина**.

> 💡 Если хочешь установить только один плагин для всех типов графиков — выбирай **Monium all charts generator**. Он включает Line, Area, Bar и Pie на табах.

## Шаг 3. Запустить плагин

1. Открой любой Figma-файл.
2. *(Опционально)* выдели фрейм или AutoLayout, в который хочешь вставить график. Если ничего не выделено, плагин создаст график на странице рядом с курсором (`600 × 400`, для Pie — `500 × 500`).
3. **Plugins → Development → Имя плагина**.
4. Откроется панель плагина справа.

## Шаг 4. Получить обновления

Когда репозиторий обновляется, делаешь `git pull` (или скачиваешь свежий ZIP). Перезагружать плагин в Figma не нужно — он перечитывает `code.js` при каждом открытии.

## Установка для команды

Локальные плагины видны только тебе. Чтобы дать плагин коллегам:

- Каждый клонирует репо у себя и импортирует через **Development → Import**.
- Либо опубликовать как **Organization Plugin** через Figma Enterprise (требует Enterprise-аккаунт).

## Что дальше

→ Открой [[Monium-All-Charts-Generator]] для обзора рекомендованного плагина или сразу страницу нужного типа: [[Chart-Line]], [[Chart-Area]], [[Chart-Bar]], [[Chart-Pie]].
