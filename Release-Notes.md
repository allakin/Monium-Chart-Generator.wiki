# Release Notes

## v2.0

> Релиз объединяет все доработки за итерацию: четыре индивидуальных плагина (Chart Line, Chart Area, Chart Bar, Chart Pie) и сводный Monium All Charts Generator получили один и тот же набор фич.

### 🆕 Новые возможности

**[[Copy-Paste|Copy / Paste exact copy]]** — точное копирование графика (включая случайные данные, цвета, позиции событий) в другой фрейм для side-by-side сравнения. Toast-уведомление при копировании.

**[[Legend|Легенда]]** — полноценная встроенная легенда во всех 4 типах. Маркеры: 14×2 rect для Line, 8×8 circle для Area/Bar/Pie. Auto-fill «Series N», обрезка длинных подписей с `…`, перенос на новую строку, пагинатор при >3 рядах. Выравнивание Left/Center/Right.

**Auto-populate формы после Paste** — клик на «Paste exact copy» сразу заполняет форму значениями скопированного графика (как «Get values from chart»), можно редактировать без лишнего клика.

### ✨ UX-улучшения

- **Auto-resizing textareas** для Y values / X labels / Legend labels / Pie values — поля растут по мере ввода.
- **Sync легенды с series count** — при изменении количества линий/area/столбиков/сегментов поле подписей автоматически дополняется или обрезается.
- **Pre-fill при включении легенды** — клик по чекбоксу «Show legend» сразу подставляет `Series 1, Series 2, ...`.
- **Scoped radio groups** — фикс бага, когда radio в одной группе сбрасывали выделение в другой.

### 🛡️ Устойчивость

- **Recursive chart detection** в объединённом плагине: чарты, обёрнутые в autolayout / group / instance, теперь корректно определяются (BFS до 200 нод).
- **Backward compat:** старые графики без новых полей не падают; для активации новых фич нужно перегенерировать (Get values → Insert).

### 📦 Monium All Charts Generator

Полностью синхронизирован с индивидуальными плагинами. Все 4 типа графиков (Line / Area / Bar / Pie) поддерживают новый функционал. Авто-переключение таба по обнаруженному типу.

### 📚 Документация

- `CHART_STYLE_GUIDE.md`: добавлены разделы про Copy/Paste, Notify from UI, Auto-populate after Paste, Legend, Pre-fill on Legend Enable.
- `MERGE_GUIDE.md`: предупреждения про stale pluginData и обязательный recursive findChartFrame.
- **Wiki** (этот раздел): полная пользовательская документация.

### ⚠️ Migration notes

Чарты, созданные до v2.0, **не получат автоматически** новые фичи (легенда, точная копия). Чтобы их активировать:
- Выдели старый чарт → **Get values from chart** → **Insert chart** (создаст новый чарт в актуальном формате).

См. [[Troubleshooting]].

---

## Previous versions

История версий до v2.0 не задокументирована в wiki. См. `git log` в репозитории.
