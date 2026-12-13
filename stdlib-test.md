# Стандартная библиотека: test

Утверждения для тестов. Каждая функция возвращает `t` при успехе и бросает ошибку с обоими значениями при провале — тест не может «молча» пройти.

```lisp
(import test)
```

> Экспортов: **6**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Утверждения

```lisp
(import test)
(assert-fixnum (+ 2 2) 4)
(assert-string (string-upcase "ok") "OK")   ; нужен (import string)
(assert-flonum (/ 1.0 3.0) 0.3333 0.001)
(assert-equal (list 1 2) (list 1 2))
(assert-throws (lambda () (/ 1 0)))
```

## Справочник

### `assert-fixnum`

```lisp
(assert-fixnum actual expected)
```

Проверяет равенство `:fixnum`; иначе бросает ошибку с обоими значениями.

Типы: `actual` : `:fixnum`, `expected` : `:fixnum`

### `assert-string`

```lisp
(assert-string actual expected)
```

Проверяет равенство строк; иначе бросает ошибку.

Типы: `actual` : `:string`, `expected` : `:string`

### `assert-bool`

```lisp
(assert-bool actual expected)
```

Проверяет булево равенство.

Типы: `actual` : `:bool`, `expected` : `:bool`

### `assert-flonum`

```lisp
(assert-flonum actual expected tolerance)
```

Проверяет `:flonum` с допуском.

Типы: `actual` : `:flonum`, `expected` : `:flonum`, `tolerance` : `:flonum`

### `assert-equal`

```lisp
(assert-equal actual expected)
```

Проверяет `equal` для любого сравнимого значения.

Типы: `actual` : `:a`, `expected` : `:a`

### `assert-throws`

```lisp
(assert-throws thunk)
```

Успех, только если форма бросила ошибку.

Типы: `thunk` : `(:func () :a)`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)