# Стандартная библиотека: test — утверждения

Модуль `test`. Экспортов: **6**.

Импорт:

```lisp
(import test)
```

## Экспорты

### `assert-fixnum`

```lisp
(assert-fixnum actual expected)
```

Типы: actual : :fixnum, expected : :fixnum.

### `assert-string`

```lisp
(assert-string actual expected)
```

Типы: actual : :string, expected : :string.

### `assert-bool`

```lisp
(assert-bool actual expected)
```

Типы: actual : :bool, expected : :bool.

### `assert-flonum`

```lisp
(assert-flonum actual expected tolerance)
```

Типы: actual : :flonum, expected : :flonum, tolerance : :flonum.

### `assert-equal`

```lisp
(assert-equal actual expected)
```

Типы: actual : :a, expected : :a.

### `assert-throws`

```lisp
(assert-throws thunk)
```

Типы: thunk : (:func () :a).

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
