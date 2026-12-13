# Стандартная библиотека: ml

Метрики и подготовка данных: среднее, ошибки, точность, разбиение на train/test, масштабирование. Моделей и оптимизаторов здесь нет — это `dl`.

```lisp
(import ml)
```

> Экспортов: **13**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Метрики

```lisp
(import ml)
(import collections)
(mean (list 1 2 3 4))        ; => 2.5
(mse (list 1.0 2.0) (list 1.0 4.0)) ; => 2.0
(rmse (list 1.0 2.0) (list 1.0 4.0)) ; => 1.414...
(accuracy (list 1 0 1) (list 1 1 1)) ; => 0.666...
```

### Данные и классификация

```lisp
(train-part (range 10) 0.8)   ; первые 8
(test-part (range 10) 0.8)    ; последние 2
(minmax-scale (list 1.0 2.0 3.0)) ; => (0.0 0.5 1.0)
(precision (list 1 0 1 1) (list 1 0 0 1))
(recall    (list 1 0 1 1) (list 1 0 0 1))
(f1        (list 1 0 1 1) (list 1 0 0 1))
```

### Тензорная метрика

```lisp
(t-mse (tensor ((1.0 2.0))) (tensor ((1.0 4.0)))) ; => 2.0
```

## Справочник

### `mean`

```lisp
(mean xs)
```

Среднее непустого списка `:flonum`; целые расширяются до `:flonum`.

Типы: `xs` : `(:list :flonum)`

### `mse`

```lisp
(mse pred actual)
```

Средняя квадратичная ошибка двух списков.

Типы: `pred` : `(:list :flonum)`, `actual` : `(:list :flonum)`

### `mae`

```lisp
(mae pred actual)
```

Средняя абсолютная ошибка.

Типы: `pred` : `(:list :flonum)`, `actual` : `(:list :flonum)`

### `rmse`

```lisp
(rmse pred actual)
```

Корень из MSE.

Типы: `pred` : `(:list :flonum)`, `actual` : `(:list :flonum)`

### `accuracy`

```lisp
(accuracy pred actual)
```

Доля совпавших бинарных меток.

Типы: `pred` : `(:list :a)`, `actual` : `(:list :a)`

### `train-part`

```lisp
(train-part xs ratio)
```

Первые `ratio` элементов; пустая часть — `nil`.

Типы: `xs` : `(:list :a)`, `ratio` : `:flonum`

### `test-part`

```lisp
(test-part xs ratio)
```

Остаток после `ratio`; пустая часть — `nil`.

Типы: `xs` : `(:list :a)`, `ratio` : `:flonum`

### `minmax-scale`

```lisp
(minmax-scale xs)
```

Линейно масштабирует значения в `0..1`; вырожденный вход даёт нули.

Типы: `xs` : `(:list :flonum)`

### `standardize`

```lisp
(standardize xs)
```

Центрирует и делит на стандартное отклонение; вырожденный вход даёт нули.

Типы: `xs` : `(:list :flonum)`

### `t-mse`

```lisp
(t-mse pred actual)
```

MSE для 1-D `:f32`-тензора.

Типы: `pred` : `(:tensor :f32 (_))`, `actual` : `(:tensor :f32 (_))`

### `precision`

```lisp
(precision pred actual)
```

Точность бинарной классификации; нулевой знаменатель — `0.0`.

Типы: `pred` : `(:list :fixnum)`, `actual` : `(:list :fixnum)`

### `recall`

```lisp
(recall pred actual)
```

Полнота бинарной классификации; нулевой знаменатель — `0.0`.

Типы: `pred` : `(:list :fixnum)`, `actual` : `(:list :fixnum)`

### `f1`

```lisp
(f1 pred actual)
```

F1-мера бинарной классификации.

Типы: `pred` : `(:list :fixnum)`, `actual` : `(:list :fixnum)`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)