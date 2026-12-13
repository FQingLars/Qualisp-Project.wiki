# Стандартная библиотека: log — уровни и stderr

Модуль `log`. Экспортов: **7**.

Импорт:

```lisp
(import log)
```

## Экспорты

### `*log-level*`

Константа. Тип: `:fixnum`.

### `set-log-level!`

```lisp
(set-log-level! level)
```

Типы: level : :fixnum.

### `log-enabled?`

```lisp
(log-enabled? level)
```

Типы: level : :fixnum.

### `log-debug`

```lisp
(log-debug message)
```

Типы: message : :string.

### `log-info`

```lisp
(log-info message)
```

Типы: message : :string.

### `log-warn`

```lisp
(log-warn message)
```

Типы: message : :string.

### `log-error`

```lisp
(log-error message)
```

Типы: message : :string.

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
