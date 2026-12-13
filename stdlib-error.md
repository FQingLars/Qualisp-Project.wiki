# Стандартная библиотека: error — ошибки и предусловия

Модуль `error`. Экспортов: **18**.

Импорт:

```lisp
(import error)
```

## Экспорты

### `call-frame`

```lisp
(call-frame name file line form)
```

Конструктор структуры.

Поля: name : :symbol, file : :string, line : :fixnum, form : :string.

### `error`

```lisp
(error message cause traceback kind)
```

Конструктор структуры.

Поля: message : :string, cause : (:option :atom), traceback : (:option (:list (:struct call-frame))), kind : :symbol.

### `make-error`

```lisp
(make-error message kind)
```

Типы: message : :string, kind : :symbol.

### `with-cause`

```lisp
(with-cause e cause)
```

Типы: e : (:struct error), cause : :atom.

### `error-message`

```lisp
(error-message e)
```

Типы: e : (:struct error).

### `error-cause`

```lisp
(error-cause e)
```

Типы: e : (:struct error).

### `error-traceback`

```lisp
(error-traceback e)
```

Типы: e : (:struct error).

### `error-kind`

```lisp
(error-kind e)
```

Типы: e : (:struct error).

### `error-of?`

```lisp
(error-of? e kind)
```

Типы: e : (:struct error), kind : :symbol.

### `call-frame-name`

```lisp
(call-frame-name f)
```

Типы: f : (:struct call-frame).

### `call-frame-file`

```lisp
(call-frame-file f)
```

Типы: f : (:struct call-frame).

### `call-frame-line`

```lisp
(call-frame-line f)
```

Типы: f : (:struct call-frame).

### `call-frame-form`

```lisp
(call-frame-form f)
```

Типы: f : (:struct call-frame).

### `runtime-error`

Константа. Тип: `:symbol`.

### `parse-error`

Константа. Тип: `:symbol`.

### `type-error`

Константа. Тип: `:symbol`.

### `io-error`

Константа. Тип: `:symbol`.

### `user-error`

Константа. Тип: `:symbol`.

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
