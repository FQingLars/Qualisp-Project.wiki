# Стандартная библиотека: collections

Свёртки и поиск по спискам. Модуль намеренно небольшой: `map`/`filter`/`reduce` — примитивы, а здесь собраны удобные надстройки и варианты, которые могут вернуть `nil`.

```lisp
(import collections)
```

> Экспортов: **14**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Свёртки

```lisp
(import collections)
(sum (list 1 2 3 4))                  ; => 10
(any (lambda ((x . :fixnum)) (> x 3)) (list 1 2 4))   ; => t
(all (lambda ((x . :fixnum)) (> x 0)) (list 1 2 3))   ; => t
(count-if (lambda ((x . :fixnum)) (> x 2)) (list 1 3 4)) ; => 2
```

### Поиск и срезы

```lisp
(range 5)                    ; => (0 1 2 3 4)
(find (lambda ((x . :fixnum)) (> x 2)) (list 1 2 3 4)) ; => 3
(position (lambda ((x . :fixnum)) (= x 3)) (list 1 2 3)) ; => 2
(unique (list 1 2 1 3 2))    ; => (1 2 3)
(keep-positive (list -1 0 2 3)) ; => (2 3)
```

## Справочник

### `sum`

```lisp
(sum xs)
```

Сумма списка `:fixnum`.

Типы: `xs` : `(:list :fixnum)`

### `keep-positive`

```lisp
(keep-positive xs)
```

Оставляет положительные элементы; результат — `(:option (:list :fixnum))`, потому что список может опустеть.

Типы: `xs` : `(:list :fixnum)`

### `any`

```lisp
(any p xs)
```

Истина, если предикат верен хотя бы для одного элемента.

Типы: `p` : `(:func (:a) :bool)`, `xs` : `(:list :a)`

### `all`

```lisp
(all p xs)
```

Истина, если предикат верен для всех элементов.

Типы: `p` : `(:func (:a) :bool)`, `xs` : `(:list :a)`

### `count-if`

```lisp
(count-if p xs)
```

Считает элементы, для которых предикат верен.

Типы: `p` : `(:func (:a) :bool)`, `xs` : `(:list :a)`

### `last`

```lisp
(last xs)
```

Последний элемент непустого списка.

Типы: `xs` : `(:list :a)`

### `range`

```lisp
(range n)
```

Список `0..n-1`; при `n <= 0` — `nil`.

Типы: `n` : `:fixnum`

### `find`

```lisp
(find p xs)
```

Первый элемент, удовлетворяющий предикату, или `nil`.

Типы: `p` : `(:func (:a) :bool)`, `xs` : `(:list :a)`

### `position`

```lisp
(position p xs)
```

Индекс первого элемента, удовлетворяющего предикату, или `nil`.

Типы: `p` : `(:func (:a) :bool)`, `xs` : `(:list :a)`

### `take-while`

```lisp
(take-while p xs)
```

Префикс, пока предикат верен; может быть пустым.

Типы: `p` : `(:func (:a) :bool)`, `xs` : `(:list :a)`

### `drop-while`

```lisp
(drop-while p xs)
```

Остаток после первого неверного предиката.

Типы: `p` : `(:func (:a) :bool)`, `xs` : `(:list :a)`

### `zip-with`

```lisp
(zip-with f xs ys)
```

Свёртка двух списков функцией до короткого; результат — option-список.

Типы: `f` : `(:func (:a :b) :c)`, `xs` : `(:list :a)`, `ys` : `(:list :b)`

### `member?`

```lisp
(member? x xs)
```

Проверяет наличие элемента через `equal`; принимает option-список.

Типы: `x` : `:a`, `xs` : `(:option (:list :a))`

### `unique`

```lisp
(unique xs)
```

Убирает повторы, сохраняя порядок первого появления.

Типы: `xs` : `(:list :a)`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)