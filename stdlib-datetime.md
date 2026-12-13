# Стандартная библиотека: datetime

UTC-календарь, ISO-8601 и таймеры. Локальных таймзон нет; все даты — UTC, время берётся из системных часов.

```lisp
(import datetime)
```

> Экспортов: **14**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### UTC и ISO

```lisp
(import datetime)
(defvar e 1700000000)
(epoch->utc e)          ; структура utc-datetime
(iso-utc e)             ; => "2023-11-14T22:13:20Z"
(parse-iso-utc "2024-01-02") ; epoch начала дня
(now-iso)
```

### Таймеры

```lisp
(defvar t (timer-start))
(sleep-ms 10)
(timer-elapsed-ms t)    ; примерно 10
(seconds->hms 3661)     ; => (1 1 1)
(elapsed (+ 1 2))       ; печатает время, возвращает 3
```

## Справочник

### `utc-datetime`

```lisp
(:struct utc-datetime)
```

Структура UTC-даты: год, месяц, день, час, минута, секунда.

Поля:

- `year` — `:fixnum`
- `month` — `:fixnum`
- `day` — `:fixnum`
- `hour` — `:fixnum`
- `minute` — `:fixnum`
- `second` — `:fixnum`

### `epoch->utc`

```lisp
(epoch->utc epoch)
```

Переводит epoch-секунды в `utc-datetime`.

Типы: `epoch` : `:fixnum`

### `utc->epoch`

```lisp
(utc->epoch dt)
```

Переводит `utc-datetime` в epoch-секунды.

Типы: `dt` : `(:struct utc-datetime)`

### `iso-utc`

```lisp
(iso-utc epoch)
```

Форматирует epoch как `YYYY-MM-DDTHH:MM:SSZ`.

Типы: `epoch` : `:fixnum`

### `iso-utc-date`

```lisp
(iso-utc-date epoch)
```

Форматирует epoch как `YYYY-MM-DD`.

Типы: `epoch` : `:fixnum`

### `parse-iso-utc`

```lisp
(parse-iso-utc s)
```

Разбирает ISO-8601; принимает дату без времени.

Типы: `s` : `:string`

### `now-iso`

```lisp
(now-iso)
```

Текущее UTC-время в ISO-8601.

### `seconds->hms`

```lisp
(seconds->hms seconds)
```

Переводит секунды в `(часы минуты секунды)`.

Типы: `seconds` : `:fixnum`

### `timer-start`

```lisp
(timer-start)
```

Метка монотонного таймера.

### `timer-elapsed-ms`

```lisp
(timer-elapsed-ms start)
```

Миллисекунды с момента `timer-start`.

Типы: `start` : `:fixnum`

### `elapsed-ms`

```lisp
(elapsed-ms start end)
```

Разница двух меток в миллисекундах.

Типы: `start` : `:fixnum`, `end` : `:fixnum`

### `elapsed`

```lisp
(elapsed expr :syntax)
```

Макрос: измеряет форму, печатает время и возвращает значение.

Типы: `expr`, `:syntax`

### `div-floor`

```lisp
(div-floor a b)
```

Деление с округлением вниз для положительного делителя.

Типы: `a` : `:fixnum`, `b` : `:fixnum`

### `pad`

```lisp
(pad s n)
```

Дополняет число нулями слева до ширины `n`.

Типы: `s` : `:string`, `n` : `:fixnum`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)