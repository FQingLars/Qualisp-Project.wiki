# Стандартная библиотека: dl — слои, потери и оптимизаторы

Модуль `dl`. Экспортов: **36**.

Импорт:

```lisp
(import dl)
```

## Экспорты

### `glorot-scale`

```lisp
(glorot-scale fan-in fan-out)
```

Типы: fan-in : :fixnum, fan-out : :fixnum.

### `he-scale`

```lisp
(he-scale fan-in)
```

Типы: fan-in : :fixnum.

### `mae-loss`

```lisp
(mae-loss yhat y)
```

Типы: yhat : (:tensor :f32 :any), y : (:tensor :f32 :any).

### `layernorm`

```lisp
(layernorm x eps)
```

Типы: x : (:tensor :f32 (_ _)), eps : :flonum.

### `embedding-lookup`

```lisp
(embedding-lookup rows table)
```

Типы: rows : (:tensor :i64 (_)), table : (:tensor :f32 (_ _)).

### `init-weights`

```lisp
(init-weights rows cols scale)
```

Типы: rows : :fixnum, cols : :fixnum, scale : :flonum.

### `init-bias`

```lisp
(init-bias cols)
```

Типы: cols : :fixnum.

### `sgd-update!`

```lisp
(sgd-update! w grad lr)
```

Типы: w : (:tensor :f32 (_ _)), grad : (:tensor :f32 (_ _)), lr : :flonum.

### `adam-update!`

```lisp
(adam-update! st grad lr)
```

Типы: st : (:struct adam-state), grad : (:tensor :f32 :any), lr : :flonum.

### `conv2d-forward`

```lisp
(conv2d-forward x w b stride pad)
```

Типы: x : (:tensor :f32 (_ _ _ _)), w : (:tensor :f32 (_ _ _ _)), b : (:tensor :f32 (_ _ _)), stride : :fixnum, pad : :fixnum.

### `apply-mask`

```lisp
(apply-mask x mask)
```

Типы: x : (:tensor :f32 (_ _)), mask : (:tensor :f32 (_ _)).

### `dropout`

```lisp
(dropout x p)
```

Типы: x : (:tensor :f32 (_ _)), p : :flonum.

### `scaled-dot-attention`

```lisp
(scaled-dot-attention q k v scale)
```

Типы: q : (:tensor :f32 (_ _ _)), k : (:tensor :f32 (_ _ _)), v : (:tensor :f32 (_ _ _)), scale : :flonum.

### `cross-entropy`

```lisp
(cross-entropy logits targets)
```

Типы: logits : (:tensor :f32 :any), targets : (:tensor :f32 :any).

### `cross-entropy-labels`

```lisp
(cross-entropy-labels logits labels classes)
```

Типы: logits : (:tensor :f32 :any), labels : (:tensor :i64 (_)), classes : :fixnum.

### `accuracy-labels`

```lisp
(accuracy-labels logits labels)
```

Типы: logits : (:tensor :f32 :any), labels : (:tensor :i64 (_)).

### `clip-by-norm`

```lisp
(clip-by-norm w max-norm)
```

Типы: w : (:tensor :f32 (_ _)), max-norm : :flonum.

### `lr-decay`

```lisp
(lr-decay base decay step)
```

Типы: base : :flonum, decay : :flonum, step : :fixnum.

### `adam-state`

```lisp
(adam-state param m v step)
```

Конструктор структуры.

Поля: param : (:tensor :f32 :any), m : (:tensor :f32 :any), v : (:tensor :f32 :any), step : :fixnum.

### `linear-gradients`

```lisp
(linear-gradients dw db)
```

Конструктор структуры.

Поля: dw : (:tensor :f32 (_ _)), db : (:tensor :f32 (_ _)).

### `linear-model`

```lisp
(linear-model w b)
```

Конструктор структуры.

Поля: w : (:tensor :f32 (_ _)), b : (:tensor :f32 (_ _)).

### `momentum-state`

```lisp
(momentum-state param velocity)
```

Конструктор структуры.

Поля: param : (:tensor :f32 :any), velocity : (:tensor :f32 :any).

### `momentum-init`

```lisp
(momentum-init w)
```

Типы: w : (:tensor :f32 :any).

### `momentum-step`

```lisp
(momentum-step st grad lr momentum)
```

Типы: st : (:struct momentum-state), grad : (:tensor :f32 :any), lr : :flonum, momentum : :flonum.

### `momentum-param`

```lisp
(momentum-param st)
```

Типы: st : (:struct momentum-state).

### `linear-forward`

```lisp
(linear-forward x w b)
```

Типы: x : (:tensor :f32 (_ _)), w : (:tensor :f32 (_ _)), b : (:tensor :f32 (_ _)).

### `mlp-forward`

```lisp
(mlp-forward x w1 b1 w2 b2)
```

Типы: x : (:tensor :f32 (_ _)), w1 : (:tensor :f32 (_ _)), b1 : (:tensor :f32 (_ _)), w2 : (:tensor :f32 (_ _)), b2 : (:tensor :f32 (_ _)).

### `mse-loss`

```lisp
(mse-loss yhat y)
```

Типы: yhat : (:tensor :f32 :any), y : (:tensor :f32 :any).

### `squared-error`

```lisp
(squared-error pred actual)
```

Типы: pred : :flonum, actual : :flonum.

### `sgd-step`

```lisp
(sgd-step w grad lr)
```

Типы: w : (:tensor :f32 (_ _)), grad : (:tensor :f32 (_ _)), lr : :flonum.

### `adam-init`

```lisp
(adam-init w)
```

Типы: w : (:tensor :f32 :any).

### `adam-step`

```lisp
(adam-step st grad lr)
```

Типы: st : (:struct adam-state), grad : (:tensor :f32 :any), lr : :flonum.

### `adam-param`

```lisp
(adam-param st)
```

Типы: st : (:struct adam-state).

### `adam-steps`

```lisp
(adam-steps st)
```

Типы: st : (:struct adam-state).

### `linear-grads`

```lisp
(linear-grads x y w b)
```

Типы: x : (:tensor :f32 (_ _)), y : (:tensor :f32 (_ _)), w : (:tensor :f32 (_ _)), b : (:tensor :f32 (_ _)).

### `linear-regression-step`

```lisp
(linear-regression-step x y w b lr)
```

Типы: x : (:tensor :f32 (_ _)), y : (:tensor :f32 (_ _)), w : (:tensor :f32 (_ _)), b : (:tensor :f32 (_ _)), lr : :flonum.

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
