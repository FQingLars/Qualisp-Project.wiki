# Стандартная библиотека: log

Маленький логгер в stderr с уровнями debug/info/warn/error. Формат строки: `TIMESTAMP LEVEL message`.

```lisp
(import log)
```

> Экспортов: **7**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Уровни

```lisp
(import log)
(log-info "server started")
(log-warn "slow request")
(set-log-level! 0)
(log-debug "details")
(log-enabled? 3)   ; => t
(set-log-level! 4) ; выключить
(log-enabled? 1)   ; => nil
```

## Справочник

### `*log-level*`

```lisp
*log-level*
```

Текущий порог: 0 debug, 1 info, 2 warn, 3 error, 4 off.

Тип: `value` : `:fixnum`

### `set-log-level!`

```lisp
(set-log-level! level)
```

Меняет порог логирования.

Типы: `level` : `:fixnum`

### `log-enabled?`

```lisp
(log-enabled? level)
```

Проверяет, будет ли сообщение уровня `n` напечатано.

Типы: `level` : `:fixnum`

### `log-debug`

```lisp
(log-debug message)
```

Пишет сообщение уровня debug в stderr.

Типы: `message` : `:string`

### `log-info`

```lisp
(log-info message)
```

Пишет сообщение уровня info в stderr.

Типы: `message` : `:string`

### `log-warn`

```lisp
(log-warn message)
```

Пишет сообщение уровня warn в stderr.

Типы: `message` : `:string`

### `log-error`

```lisp
(log-error message)
```

Пишет сообщение уровня error в stderr.

Типы: `message` : `:string`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)