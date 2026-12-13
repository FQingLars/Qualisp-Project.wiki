# Стандартная библиотека: datetime — UTC, ISO-8601 и таймеры

Модуль `datetime`. Экспортов: **14**.

Импорт:

```lisp
(import datetime)
```

## Экспорты

### `utc-datetime`

```lisp
(utc-datetime year month day hour minute second)
```

Конструктор структуры.

Поля: year : :fixnum, month : :fixnum, day : :fixnum, hour : :fixnum, minute : :fixnum, second : :fixnum.

### `epoch->utc`

```lisp
(epoch->utc epoch)
```

Типы: epoch : :fixnum.

### `utc->epoch`

```lisp
(utc->epoch dt)
```

Типы: dt : (:struct utc-datetime).

### `iso-utc`

```lisp
(iso-utc epoch)
```

Типы: epoch : :fixnum.

### `iso-utc-date`

```lisp
(iso-utc-date epoch)
```

Типы: epoch : :fixnum.

### `parse-iso-utc`

```lisp
(parse-iso-utc s)
```

Типы: s : :string.

### `now-iso`

```lisp
(now-iso)
```

### `seconds->hms`

```lisp
(seconds->hms seconds)
```

Типы: seconds : :fixnum.

### `timer-start`

```lisp
(timer-start)
```

### `timer-elapsed-ms`

```lisp
(timer-elapsed-ms start)
```

Типы: start : :fixnum.

### `elapsed-ms`

```lisp
(elapsed-ms start end)
```

Типы: start : :fixnum, end : :fixnum.

### `elapsed`

```lisp
(elapsed expr :syntax)
```

Макрос.

### `div-floor`

```lisp
(div-floor a b)
```

Типы: a : :fixnum, b : :fixnum.

### `pad`

```lisp
(pad s n)
```

Типы: s : :string, n : :fixnum.

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
