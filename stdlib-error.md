# Стандартная библиотека: error

Структурированные ошибки: сообщение, категория, причина и трассировка. Рантайм создаёт такие значения в `catch-error`; модуль даёт типизированный доступ и конструкторы категорий.

```lisp
(import error)
```

> Экспортов: **18**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Поймать и разобрать ошибку

```lisp
(import error)
(defvar r (catch-error (lambda () (/ 1 0))))
(result-ok? r)                     ; => nil
(defvar e (result-error r))
(error-kind e)                     ; => 'runtime
(string-contains (error-message e) "zero")
```

### Своя категория

```lisp
(defvar e (with-cause (make-error "нет файла" 'io-error) 'open))
(error-of? e 'io-error)            ; => t
(error-cause e)                    ; => 'open
(call-frame-line (car (error-traceback e)))
```

## Справочник

### `call-frame`

```lisp
(:struct call-frame)
```

Структура одного кадра трассировки: имя функции, файл, строка и текст формы.

Поля:

- `name` — `:symbol`
- `file` — `:string`
- `line` — `:fixnum`
- `form` — `:string`

### `error`

```lisp
(:struct error)
```

Структура ошибки: сообщение, причина, трассировка и категория.

Поля:

- `message` — `:string`
- `cause` — `(:option :atom)`
- `traceback` — `(:option (:list (:struct call-frame)))`
- `kind` — `:symbol`

### `make-error`

```lisp
(make-error message kind)
```

Создаёт `error` с сообщением и категорией; причина и трассировка пустые.

Типы: `message` : `:string`, `kind` : `:symbol`

### `with-cause`

```lisp
(with-cause e cause)
```

Возвращает копию ошибки с новой причиной.

Типы: `e` : `(:struct error)`, `cause` : `:atom`

### `error-message`

```lisp
(error-message e)
```

Сообщение ошибки.

Типы: `e` : `(:struct error)`

### `error-cause`

```lisp
(error-cause e)
```

Причина ошибки или `nil`.

Типы: `e` : `(:struct error)`

### `error-traceback`

```lisp
(error-traceback e)
```

Список кадров `call-frame` или `nil`.

Типы: `e` : `(:struct error)`

### `error-kind`

```lisp
(error-kind e)
```

Категория ошибки (`runtime`, `parse`, `type`, `io`, `user`).

Типы: `e` : `(:struct error)`

### `error-of?`

```lisp
(error-of? e kind)
```

Проверяет, что значение — `error` указанной категории.

Типы: `e` : `(:struct error)`, `kind` : `:symbol`

### `call-frame-name`

```lisp
(call-frame-name f)
```

Имя функции в кадре.

Типы: `f` : `(:struct call-frame)`

### `call-frame-file`

```lisp
(call-frame-file f)
```

Файл кадра.

Типы: `f` : `(:struct call-frame)`

### `call-frame-line`

```lisp
(call-frame-line f)
```

Строка кадра.

Типы: `f` : `(:struct call-frame)`

### `call-frame-form`

```lisp
(call-frame-form f)
```

Печатный текст формы кадра.

Типы: `f` : `(:struct call-frame)`

### `runtime-error`

```lisp
runtime-error
```

Символ категории `runtime`.

Тип: `value` : `:symbol`

### `parse-error`

```lisp
parse-error
```

Символ категории `parse`.

Тип: `value` : `:symbol`

### `type-error`

```lisp
type-error
```

Символ категории `type`.

Тип: `value` : `:symbol`

### `io-error`

```lisp
io-error
```

Символ категории `io`.

Тип: `value` : `:symbol`

### `user-error`

```lisp
user-error
```

Символ категории `user`.

Тип: `value` : `:symbol`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)