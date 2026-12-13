# Стандартная библиотека: ml — метрики и подготовка данных

Модуль `ml`. Экспортов: **13**.

Импорт:

```lisp
(import ml)
```

## Экспорты

### `mean`

```lisp
(mean xs)
```

Типы: xs : (:list :flonum).

### `mse`

```lisp
(mse pred actual)
```

Типы: pred : (:list :flonum), actual : (:list :flonum).

### `mae`

```lisp
(mae pred actual)
```

Типы: pred : (:list :flonum), actual : (:list :flonum).

### `rmse`

```lisp
(rmse pred actual)
```

Типы: pred : (:list :flonum), actual : (:list :flonum).

### `accuracy`

```lisp
(accuracy pred actual)
```

Типы: pred : (:list :a), actual : (:list :a).

### `train-part`

```lisp
(train-part xs ratio)
```

Типы: xs : (:list :a), ratio : :flonum.

### `test-part`

```lisp
(test-part xs ratio)
```

Типы: xs : (:list :a), ratio : :flonum.

### `minmax-scale`

```lisp
(minmax-scale xs)
```

Типы: xs : (:list :flonum).

### `standardize`

```lisp
(standardize xs)
```

Типы: xs : (:list :flonum).

### `t-mse`

```lisp
(t-mse pred actual)
```

Типы: pred : (:tensor :f32 (_)), actual : (:tensor :f32 (_)).

### `precision`

```lisp
(precision pred actual)
```

Типы: pred : (:list :fixnum), actual : (:list :fixnum).

### `recall`

```lisp
(recall pred actual)
```

Типы: pred : (:list :fixnum), actual : (:list :fixnum).

### `f1`

```lisp
(f1 pred actual)
```

Типы: pred : (:list :fixnum), actual : (:list :fixnum).

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
