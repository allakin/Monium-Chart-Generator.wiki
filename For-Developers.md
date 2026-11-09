# For Developers

Если ты разработчик и собираешься менять плагины — эта страница для тебя.

## Структура репозитория

```
Monium Chart Generator/
├── CHART_STYLE_GUIDE.md         ← spec всех стилей, паттернов, фичей
├── MERGE_GUIDE.md               ← как переносить изменения в объединённый плагин
├── CHANGELOG.md                 ← история версий (секции добавляет воркфлоу релиза)
├── README.md
├── package.json                 ← только npm-скрипты тестов и релиза, без зависимостей
├── Chart Line/                  ← индивидуальный плагин Line
│   ├── manifest.json
│   ├── code.js                  ← всё, что выполняется в плагине Figma
│   └── ui.html                  ← UI в iframe
├── Chart Area/
├── Chart Bar/
├── Chart Pie/
├── Monium all charts generator/ ← объединённый плагин (источник истины для прода)
│   ├── manifest.json
│   ├── code.js                  (~3000 строк)
│   └── ui.html                  (~1900 строк)
├── tests/                       ← автотесты на node:test + мок Figma Plugin API
│   ├── helpers/                 ← харнесс: figma-mock, load-plugin, load-ui, …
│   ├── README.md                ← устройство харнесса, известные баги (todo)
│   └── MANUAL_QA.md             ← ручной чек-лист для того, что не покрыть автотестами
├── scripts/                     ← release-notes, bump-version, changelog-prepend
├── .github/workflows/           ← тесты по плагинам + Release draft / Publish release
└── .claude/skills/              ← проектные скиллы Claude Code (тесты, мерж)
```

Вики живёт в отдельном репозитории `Monium-Chart-Generator.wiki` (GitHub Wiki), а не в папке основного репо.

## Workflow внесения изменений

1. **Прочитай `CHART_STYLE_GUIDE.md`** — там описан общий стиль, палитра, паттерны (re-generation, copy/paste, legend, и т.д.). Это спецификация.
2. **Изменения вноси сначала в индивидуальный плагин** (Chart Line / Area / Bar / Pie) — там проще тестировать и легче читать diff.
3. **Затем смержи в объединённый** — следуй `MERGE_GUIDE.md`. Там описана процедура шаг за шагом.
4. **Прогони тесты** — `npm test` (или скилл `/plugins-chart-test-skill` в Claude Code). Сьюта каждого типа гоняется и против отдельного плагина, и против вкладки сводного — расхождение реализаций сразу видно.
5. **Обнови `CHART_STYLE_GUIDE.md`** если изменения затрагивают паттерны / стили.
6. **Обнови wiki** если изменения затрагивают пользовательское поведение — страницу возможности и [[Whats-New]].

> Общие хелперы (парсинг осей, палитра, подбор цветов) должны быть **побайтно одинаковыми** во всех пяти `code.js` — `tests/helpers-unit.test.js` сравнивает копии.

## Архитектура `code.js`

Каждый плагин (или объединённый) содержит:

1. **PALETTE** — массив из 68 RGB-цветов.
2. **selectDistinctColors(count)** — greedy maximin отбор цветов по перцептивному расстоянию OKLab ΔE с учётом протанопии и дейтеранопии (`PALETTE_LAB`, `paletteDistance`, `orderForAdjacency`).
3. **Константы стилей** — `COLOR_GRID`, `COLOR_AXIS`, `AXIS_OPACITY`, `PAD_*`, `DEFAULT_*`.
4. **Selection tracking** — `getSelectedFrame`, `getTargetFrame`; для «Insert chart» без выделения хранится ссылка на последний фрейм, а не id (`figma.getNodeById` недоступен при `documentAccess: dynamic-page`).
5. **Chart detection** — `findChartFrame` (BFS через фреймы, группы, инстансы и секции, лимит 300 узлов; переименованный фрейм с `chartParams` тоже считается; от слоя внутри графика — подъём к графику), `detectChartType`, `readChartParams`, fallback parser по слоям.
6. **Парсинг осей** *(v2.5.1)* — `parseAxisLabel` (пробелы между разрядами, `k`/`kk`/`kkk`, отделение единицы), `sharedAxisUnit`, `withAxisUnit`, `parseYLabelTexts` / `parseXLabelTexts`. В `ui.html` — парный `parseAxisNumber`.
7. **Пикер цветов** *(v2.5)* — сообщения `recolor` (перекрасить серию выделенного графика без перегенерации) и `suggest-colors` (подобрать «Auto»-цвет); в `chartParams` — `lineColors` / `areaColors` / `barColors` / `segmentColors` и флаг `customColors`.
8. **sendSelection()** — постит сообщение в UI с информацией о выделении.
9. **prepareContainer / insertAndNotify / groupNodes** — общие утилиты (только в unified).
10. **Drawing helpers** — `drawGrid*`, `drawYLabels*`, `drawXLabels*`, `buildCurvePath*`, и т.д.
11. **Legend helpers** — `measureLegendItems`, `packLegendRows`, `drawLegend`, `drawPaginator`.
12. **Event bars** — `buildEventSegments` (нормализованные 0..1), `drawEventSegments`.
13. **Per-type generate functions** — `generateLineChart(msg, exactData)`, `generateAreaChart`, и т.д.
14. **MAIN** — `figma.showUI`, `sendSelection`, `figma.on("selectionchange", ...)`, `figma.ui.onmessage` router.

## Архитектура `ui.html`

1. **CSS** — общие стили + специфичные для секций.
2. **HTML** — tab bar (в unified), target bar, regen/copy/paste кнопки + clipboard banner, поля для каждого типа.
3. **JS:**
   - State: `currentTab`, `storedChartData`, `replaceMode`, `copiedChart`, `pendingPasteData`.
   - `switchTab(tab)` — переключение вкладок (в unified).
   - `bindRadioGroup(groupId)` — биндинг radio.
   - `autoResize(el)` — расширение textarea по высоте.
   - `populateFromChartData(d)` — заполнение формы из сохранённых параметров.
   - `regenerate()` — обработчик «Get values from chart».
   - `generate()` — обработчик «Insert chart» (читает форму, отправляет msg).
   - `copyChart() / pasteChart() / clearCopy() / updateClipboardUI()`.
   - `syncLegendLabelsToCount()` — синхронизация подписей с series count.
   - `updateLegendFieldsVisibility()` — показ/скрытие полей легенды.
   - `window.onmessage` — приём `selection` от плагина, авто-переключение таба и заполнение формы.
   - `resizeUI` + `MutationObserver` — динамическая высота окна.

## Тестирование

### Автотесты

Тесты гоняют настоящий `code.js` и `ui.html` каждого плагина в Node-песочнице с моком Figma Plugin API и проверяют построенное дерево нод. Зависимостей нет, нужен Node ≥ 20.

```bash
npm test               # все сьюты
npm run test:line      # Line (+ пикер цветов); так же test:area, test:bar, test:pie
npm run test:sizes     # матрица размеров фрейма
npm run test:ui        # UI: лоадер копирования
npm run test:watch     # перезапуск при правках
```

Тесты под новые возможности:

| Файл | Что проверяет |
|---|---|
| `*-colors.test.js`, `all-colors-ui.test.js` | пикер цветов серий во всех плагинах и в UI сводного *(v2.5)* |
| `large-numbers.test.js` | пробелы между разрядами и `k`/`kk`: парсинг, порядок и отсутствие наложений подписей, восстановление из слоёв, связка с unit *(v2.5.1)* |
| `x-unit.test.js` | поле «X axis — unit» во всех плагинах с осями *(v2.5.1)* |
| `helpers-unit.test.js` | общие хелперы и их побайтное совпадение во всех `code.js` |
| `copy-loader.test.js` | лоадер блока буфера при Copy chart |

Известные баги помечены `todo` — прогон остаётся зелёным. Подробно — `tests/README.md`. То, что автотесты проверить не могут (реальная отрисовка, буфер, шрифты, undo), — в чек-листе `tests/MANUAL_QA.md`.

В CI эти же тесты идут отдельным воркфлоу на каждый плагин — на push в `main`, `develop`, `develop-temp` и на каждый pull request.

### Ручная проверка

1. **`node --check code.js`** — статический syntax check.
2. **`node -e "..."`** — извлечь `<script>` из ui.html и проверить через `vm.createScript`:
   ```bash
   node -e "
     const fs=require('fs');
     const h=fs.readFileSync('ui.html','utf8');
     const m=h.match(/<script>([\s\S]*?)<\/script>/);
     require('vm').createScript(m[1]);
     console.log('OK');
   "
   ```
3. **Импортировать в Figma**, выделить фрейм, нажать кнопки. Console плагина: **Plugins → Development → Open console**.

## Команды-помощники

```bash
# Из корня репо
cd "Monium Chart Generator"

# Проверка всех 4 индивидуальных
for d in "Chart Line" "Chart Area" "Chart Bar" "Chart Pie"; do
  node --check "$d/code.js" && echo "$d OK"
done

# Объединённый
node --check "Monium all charts generator/code.js"
```

## Известные грабли

- **При замене глобального `.radio-option` обработчика** — пиши `bindRadioGroup(groupId)` per-группа, иначе одна группа сбрасывает другие.
- **`setPluginData`** имеет лимит ~100KB. Сейчас далеко не подходим, но если будут массивы из тысячи серий — учитывай.
- **`figma.viewport.scrollAndZoomIntoView`** иногда не работает корректно если контейнер ещё не в DOM (важно для insert).
- **Sync на `change` (не `input`)** для числовых полей, иначе пословный ввод обрезает связанные поля.
- **Stacked-режим в Area/Bar** — масштабирование `allSeries` делается **in-place**. При reuse через `exactData` НЕ применять повторно (см. [[Copy-Paste]]).

## Релизы

Версия живёт в тегах `vX.Y` и в футере окна каждого плагина (`Monium Design System vX.Y`). В `manifest.json` версия намеренно не пишется. Руками версию не проставляют — выпуск собран из двух воркфлоу:

| Воркфлоу | Когда | Что делает |
|---|---|---|
| **Release draft** | сам, на каждый push в `develop-temp` | гоняет тесты и пересобирает черновик релиза: предложенная версия, коммиты с прошлого тега, статус тестов |
| **Publish release** | вручную, с ветки `main` | тесты → версия в футерах и стайлгайде → секция в `CHANGELOG.md` → коммит, тег, GitHub Release |

Порядок: работа в `develop-temp` → PR в `main` → **Publish release** (`minor` или `major`, есть `dry_run`) → `git checkout develop-temp && git merge origin/main`.

Кнопку «Publish release» на самом черновике жать не нужно — она поставит тег на текущий `main`, где изменений из `develop-temp` может ещё не быть.

Посмотреть заметки локально:

```bash
npm run release:version                        # текущая версия в футерах
npm run release:notes -- --from v2.4 --to HEAD # что уйдёт в релиз
npm run release:bump -- 2.5                    # проставить версию руками
```

После релиза допиши пользовательское описание в [[Whats-New]].

## Скиллы для Claude Code

В `.claude/skills/` лежат два проектных скилла:

- `/plugins-chart-test-skill` — спрашивает, какой плагин прогнать, запускает тесты и отделяет реальные падения от известных багов.
- `/merge-union-chart-plugin-skill` — переносит правки из отдельных плагинов в сводный по `MERGE_GUIDE.md` и прогоняет тесты затронутых типов.

## Дополнительно

- `CHART_STYLE_GUIDE.md` — детальная спецификация всех стилей и паттернов.
- `MERGE_GUIDE.md` — процедура мерджа.
- `CHANGELOG.md` — технический список изменений по версиям.
- `tests/README.md`, `tests/MANUAL_QA.md` — устройство тестов и ручной чек-лист.
