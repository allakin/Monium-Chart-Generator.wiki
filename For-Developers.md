# For Developers

Если ты разработчик и собираешься менять плагины — эта страница для тебя.

## Структура репозитория

```
Monium Chart Generator/
├── CHART_STYLE_GUIDE.md         ← spec всех стилей, паттернов, фичей
├── MERGE_GUIDE.md               ← как переносить изменения в объединённый плагин
├── README.md
├── Chart Line/                  ← индивидуальный плагин Line
│   ├── manifest.json
│   ├── code.js                  ← всё, что выполняется в плагине Figma
│   └── ui.html                  ← UI в iframe
├── Chart Area/
├── Chart Bar/
├── Chart Pie/
├── Monium all charts generator/ ← объединённый плагин (источник истины для прода)
│   ├── manifest.json
│   ├── code.js                  (~1700 строк)
│   └── ui.html                  (~1100 строк)
└── wiki/                        ← эта документация (markdown)
```

## Workflow внесения изменений

1. **Прочитай `CHART_STYLE_GUIDE.md`** — там описан общий стиль, палитра, паттерны (re-generation, copy/paste, legend, и т.д.). Это спецификация.
2. **Изменения вноси сначала в индивидуальный плагин** (Chart Line / Area / Bar / Pie) — там проще тестировать и легче читать diff.
3. **Затем смержи в объединённый** — следуй `MERGE_GUIDE.md`. Там описана процедура шаг за шагом.
4. **Обнови `CHART_STYLE_GUIDE.md`** если изменения затрагивают паттерны / стили.
5. **Обнови wiki** (этот раздел) если изменения затрагивают пользовательское поведение.

## Архитектура `code.js`

Каждый плагин (или объединённый) содержит:

1. **PALETTE** — массив из 75 RGB-цветов.
2. **selectDistinctColors(count)** — greedy maximin отбор цветов.
3. **Константы стилей** — `COLOR_GRID`, `COLOR_AXIS`, `AXIS_OPACITY`, `PAD_*`, `DEFAULT_*`.
4. **Selection tracking** — `lastSelectedFrameId`, `getSelectedFrame`, `getTargetFrame`.
5. **Chart detection** — `findChartFrame` (BFS для unified), `detectChartType`, `readChartParams`, fallback parser.
6. **sendSelection()** — постит сообщение в UI с информацией о выделении.
7. **prepareContainer / insertAndNotify / groupNodes** — общие утилиты (только в unified).
8. **Drawing helpers** — `drawGrid*`, `drawYLabels*`, `drawXLabels*`, `buildCurvePath*`, и т.д.
9. **Legend helpers** — `measureLegendItems`, `packLegendRows`, `drawLegend`, `drawPaginator`.
10. **Event bars** — `buildEventSegments` (нормализованные 0..1), `drawEventSegments`.
11. **Per-type generate functions** — `generateLineChart(msg, exactData)`, `generateAreaChart`, и т.д.
12. **MAIN** — `figma.showUI`, `sendSelection`, `figma.on("selectionchange", ...)`, `figma.ui.onmessage` router.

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

Локально нельзя «запустить» плагин полноценно — Figma API доступен только внутри Figma. Что можно сделать:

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

## Дополнительно

- `CHART_STYLE_GUIDE.md` — детальная спецификация всех стилей и паттернов.
- `MERGE_GUIDE.md` — процедура мерджа.
- [[Release-Notes]] — что было сделано в каждой версии.
