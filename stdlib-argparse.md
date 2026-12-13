# Стандартная библиотека: argparse

Тонкий сканер `(command-line-args)`: флаги, значения опций и позиционные аргументы. Это не парсер схемы — приложение само решает, какие опции существуют.

```lisp
(import argparse)
```

> Экспортов: **4**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Разбор argv

```lisp
(import argparse)
(defvar args (command-line-args))   ; ("script.qlsp" "--verbose" "--out" "x")
(flag? args "verbose")              ; => t
(option-value args "out")           ; => "x"
(require-option args "out")         ; => "x" или throw
(positionals args (list "out"))     ; => nil
```

## Справочник

### `flag?`

```lisp
(flag? args name)
```

Есть ли в аргументах `--name` или `-name`.

Типы: `args` : `(:list :string)`, `name` : `:string`

### `option-value`

```lisp
(option-value args name)
```

Значение опции `--name value` или `--name=value`; иначе `nil`.

Типы: `args` : `(:list :string)`, `name` : `:string`

### `require-option`

```lisp
(require-option args name)
```

Значение обязательной опции или `throw`.

Типы: `args` : `(:list :string)`, `name` : `:string`

### `positionals`

```lisp
(positionals args value-options)
```

Позиционные аргументы после argv[0], кроме опций и их значений.

Типы: `args` : `(:list :string)`, `value-options` : `(:option (:list :string))`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)