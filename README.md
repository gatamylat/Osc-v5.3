# OSC v5.3 — Operator Session Console

> *"The body was meat. Case fell into the prison of his own flesh."*
> — William Gibson, Neuromancer

Терминальный трекер сессий для глубокой работы. Вдохновлён кибердекой из «Нейроманта».

## Что нового в v5.3 (iPad Edition)

### Адаптивный дизайн для iPad

Полная поддержка iPad mini 7 и других планшетов:

**Портретная ориентация (600px+):**
- Увеличенные шрифты (11px вместо 8px)
- Более крупные кнопки быстрых действий
- Расширенный HUD с intent сессии
- Touch-friendly размеры элементов (44px минимум)

**Ландшафтная ориентация (1000px+):**
- Центрированный терминал (max-width: 1000px)
- Ещё более крупные шрифты (12px)
- Оптимизированные отступы
- Полный HUD: SESSION | INTENT | TASK | LOAD | STREAK

**Touch-оптимизации:**
- Минимальный размер кнопок 44x44px (Apple HIG)
- Увеличенные зоны тапа для автокомплита
- Удобный промпт для вызова автодополнения

### HUD для планшетов

На планшетах HUD показывает больше информации:
```
SESSION: 1:23:45 | INTENT: Review Q4 metrics.. | TASK: #2 Fix bug | LOAD: MED 45 | STREAK: 3 done
```

На мобильных INTENT скрыт для экономии места.

---

## Все фичи v5.2 (Cyberdeck Edition)

### 1. Streak / Momentum
Счётчик последовательно выполненных задач.
```
| Streak: 3 tasks in a row! |
```

### 2. Session Templates ("Constructs")
```
template save "code review"   # сохранить план
template load "code review"   # загрузить в план
```

### 3. Ambient Timer
```
SESSION: 1:23:45   ← живой таймер h:mm:ss
```

### 4. Flatline Threshold
Автоматический `exit` при load ≥ 85%.
```
config flatlineScore 90   # настроить порог
```

### 5. Quick Re-entry
```
again                  # enter с тем же intent
again "new focus"      # enter с новым intent
```

---

## Полный список команд

### SESSION
- `enter <intent>` — начать сессию
- `again [intent]` — перезапустить
- `exit [outcome]` — завершить
- `status` — текущий статус

### TASKS
- `task <desc>` — создать задачу
- `done [#]` — завершить
- `fail [#] [reason]` — провалить
- `drop [#]` — бросить
- `focus [#]` — установить фокус
- `tasks` — список

### PLANNING
- `plan` — показать очередь
- `plan add <task>` — добавить
- `plan rm <#>` — удалить
- `plan clear` — очистить

### TEMPLATES
- `template` — список
- `template save <n>` — сохранить
- `template load <n>` — загрузить
- `template rm <n>` — удалить

### DECISIONS
- `decide <X> :: <Y>` — записать
- `? <X> | <Y>` — быстро

### VIEW
- `history [#]` — сессии
- `report [active]` — отчёт
- `last` — последняя
- `find <text>` — поиск
- `load` — нагрузка

### DATA
- `copy report` — буфер
- `share report` — шаринг
- `export json|csv` — экспорт
- `config` — настройки

---

## Поддерживаемые устройства

| Устройство | Ширина CSS | Адаптация |
|------------|------------|-----------|
| iPhone SE | 375px | Базовые стили (8px) |
| iPhone 14 | 390px | Базовые стили |
| iPad mini 7 | 744px | Планшетные стили (11px) |
| iPad Pro 11" | 834px | Планшетные стили |
| iPad Pro 12.9" | 1024px | Большой планшет (12px) |

## Установка на iPad

1. Открыть `index.html` в Safari
2. Тап на «Поделиться» → «На экран Домой»
3. Приложение работает в полноэкранном режиме
4. Работает офлайн как PWA

---

*"Beyond ego, beyond personality, beyond awareness, he moved..."*
