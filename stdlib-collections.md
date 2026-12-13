# Стандартная библиотека: collections — списки и свёртки

Модуль `collections`. Экспортов: **14**.

Импорт:

```lisp
(import collections)
```

## Экспорты

### `sum`

```lisp
(sum xs)
```

Типы: xs : (:list :fixnum).

### `keep-positive`

```lisp
(keep-positive xs)
```

Типы: xs : (:list :fixnum).

### `any`

```lisp
(any p xs)
```

Типы: p : (:func (:a) :bool), xs : (:list :a).

### `all`

```lisp
(all p xs)
```

Типы: p : (:func (:a) :bool), xs : (:list :a).

### `count-if`

```lisp
(count-if p xs)
```

Типы: p : (:func (:a) :bool), xs : (:list :a).

### `last`

```lisp
(last xs)
```

Типы: xs : (:list :a).

### `range`

```lisp
(range n)
```

Типы: n : :fixnum.

### `find`

```lisp
(find p xs)
```

Типы: p : (:func (:a) :bool), xs : (:list :a).

### `position`

```lisp
(position p xs)
```

Типы: p : (:func (:a) :bool), xs : (:list :a).

### `take-while`

```lisp
(take-while p xs)
```

Типы: p : (:func (:a) :bool), xs : (:list :a).

### `drop-while`

```lisp
(drop-while p xs)
```

Типы: p : (:func (:a) :bool), xs : (:list :a).

### `zip-with`

```lisp
(zip-with f xs ys)
```

Типы: f : (:func (:a :b) :c), xs : (:list :a), ys : (:list :b).

### `member?`

```lisp
(member? x xs)
```

Типы: x : :a, xs : (:option (:list :a)).

### `unique`

```lisp
(unique xs)
```

Типы: xs : (:list :a).

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
