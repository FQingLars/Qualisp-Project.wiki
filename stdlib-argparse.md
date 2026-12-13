# Стандартная библиотека: argparse — аргументы командной строки

Модуль `argparse`. Экспортов: **4**.

Импорт:

```lisp
(import argparse)
```

## Экспорты

### `flag?`

```lisp
(flag? args name)
```

Типы: args : (:list :string), name : :string.

### `option-value`

```lisp
(option-value args name)
```

Типы: args : (:list :string), name : :string.

### `require-option`

```lisp
(require-option args name)
```

Типы: args : (:list :string), name : :string.

### `positionals`

```lisp
(positionals args value-options)
```

Типы: args : (:list :string), value-options : (:option (:list :string)).

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
