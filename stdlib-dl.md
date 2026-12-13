# Стандартная библиотека: dl

Слои, потери, инициализация и оптимизаторы поверх `:f32`-тензоров и autograd. Функции чистые, кроме явных `!`-обновлений на месте.

```lisp
(import dl)
```

> Экспортов: **36**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Линейный слой и потеря

```lisp
(import dl)
(defvar x (tensor ((1.0 2.0))))
(defvar w (zeros :f32 (2 1)))
(defvar b (zeros :f32 (1 1)))
(linear-forward x w b)       ; форма (1 1)
(mse-loss (linear-forward x w b) (tensor ((3.0))))
```

### Шаг оптимизатора

```lisp
(defvar w (zeros :f32 (2 1)))
(defvar g (tensor ((0.5) (0.5))))
(defvar w2 (sgd-step w g 0.1))       ; новый тензор
(defvar st (adam-init w))
(adam-update! st g 0.001)            ; на месте, param сохраняет identity
```

### Нормализация и внимание

```lisp
(defvar h (zeros :f32 (8 16)))
(layernorm h 0.00001)                 ; форма (8 16)
(defvar q (zeros :f32 (2 5 8)))
(defvar k (zeros :f32 (2 5 8)))
(defvar v (zeros :f32 (2 5 8)))
(scaled-dot-attention q k v (/ 1.0 (sqrt 8.0))) ; (2 5 8)
```

### Свёртка и dropout

```lisp
(defvar img (zeros :f32 (2 3 32 32)))
(defvar ker (zeros :f32 (8 3 3 3)))
(defvar bias (zeros :f32 (8 1 1)))
(conv2d-forward img ker bias 1 1)    ; (2 8 32 32)
(apply-mask img (ones :f32 (2 3 32 32)))
```

### Потери и метки

```lisp
(defvar logits (zeros :f32 (4 10)))
(defvar labels (zeros :i64 (4)))
(cross-entropy-labels logits labels 10)
(accuracy-labels logits labels)
```

### Инициализация

```lisp
(defvar w (init-weights 128 64 (glorot-scale 128 64)))
(defvar b (init-bias 64))
(defvar h (he-scale 128))
```

## Справочник

### `glorot-scale`

```lisp
(glorot-scale fan-in fan-out)
```

Множитель Glorot для `randn` при инициализации весов.

Типы: `fan-in` : `:fixnum`, `fan-out` : `:fixnum`

### `he-scale`

```lisp
(he-scale fan-in)
```

Множитель He для `randn` при инициализации ReLU-слоёв.

Типы: `fan-in` : `:fixnum`

### `mae-loss`

```lisp
(mae-loss yhat y)
```

MAE по тензорам с broadcast.

Типы: `yhat` : `(:tensor :f32 :any)`, `y` : `(:tensor :f32 :any)`

### `layernorm`

```lisp
(layernorm x eps)
```

LayerNorm по последней оси: `(x - mean) / sqrt(var + eps)`.

Типы: `x` : `(:tensor :f32 (_ _))`, `eps` : `:flonum`

### `embedding-lookup`

```lisp
(embedding-lookup rows table)
```

Выбирает строки таблицы по `:i64`-индексам.

Типы: `rows` : `(:tensor :i64 (_))`, `table` : `(:tensor :f32 (_ _))`

### `init-weights`

```lisp
(init-weights rows cols scale)
```

Создаёт веса `rows × cols` с масштабом `scale`.

Типы: `rows` : `:fixnum`, `cols` : `:fixnum`, `scale` : `:flonum`

### `init-bias`

```lisp
(init-bias cols)
```

Создаёт bias-строку `(1 cols)` из нулей.

Типы: `cols` : `:fixnum`

### `sgd-update!`

```lisp
(sgd-update! w grad lr)
```

SGD-шаг на месте; сохраняет идентичность `param`.

Типы: `w` : `(:tensor :f32 (_ _))`, `grad` : `(:tensor :f32 (_ _))`, `lr` : `:flonum`

### `adam-update!`

```lisp
(adam-update! st grad lr)
```

Adam-шаг на месте; обновляет параметр и моменты, сохраняя идентичность.

Типы: `st` : `(:struct adam-state)`, `grad` : `(:tensor :f32 :any)`, `lr` : `:flonum`

### `conv2d-forward`

```lisp
(conv2d-forward x w b stride pad)
```

Свёртка `[N,C,H,W]` с bias `[O,1,1]`, stride и padding.

Типы: `x` : `(:tensor :f32 (_ _ _ _))`, `w` : `(:tensor :f32 (_ _ _ _))`, `b` : `(:tensor :f32 (_ _ _))`, `stride` : `:fixnum`, `pad` : `:fixnum`

### `apply-mask`

```lisp
(apply-mask x mask)
```

Применяет готовую маску dropout; трассируется в графе.

Типы: `x` : `(:tensor :f32 (_ _))`, `mask` : `(:tensor :f32 (_ _))`

### `dropout`

```lisp
(dropout x p)
```

Eager dropout: строит маску и масштабирует результат.

Типы: `x` : `(:tensor :f32 (_ _))`, `p` : `:flonum`

### `scaled-dot-attention`

```lisp
(scaled-dot-attention q k v scale)
```

Attention `softmax(QKᵀ·scale)·V` для `[B,T,d]`.

Типы: `q` : `(:tensor :f32 (_ _ _))`, `k` : `(:tensor :f32 (_ _ _))`, `v` : `(:tensor :f32 (_ _ _))`, `scale` : `:flonum`

### `cross-entropy`

```lisp
(cross-entropy logits targets)
```

Cross-entropy по logits и soft-target распределениям.

Типы: `logits` : `(:tensor :f32 :any)`, `targets` : `(:tensor :f32 :any)`

### `cross-entropy-labels`

```lisp
(cross-entropy-labels logits labels classes)
```

Cross-entropy по logits и `:i64`-меткам; one-hot строится на лету.

Типы: `logits` : `(:tensor :f32 :any)`, `labels` : `(:tensor :i64 (_))`, `classes` : `:fixnum`

### `accuracy-labels`

```lisp
(accuracy-labels logits labels)
```

Доля правильных `:i64`-меток.

Типы: `logits` : `(:tensor :f32 :any)`, `labels` : `(:tensor :i64 (_))`

### `clip-by-norm`

```lisp
(clip-by-norm w max-norm)
```

Обрезает тензор по L2-норме.

Типы: `w` : `(:tensor :f32 (_ _))`, `max-norm` : `:flonum`

### `lr-decay`

```lisp
(lr-decay base decay step)
```

Скорость обучения на шаге: `base / (1 + decay·step)`.

Типы: `base` : `:flonum`, `decay` : `:flonum`, `step` : `:fixnum`

### `adam-state`

```lisp
(:struct adam-state)
```

Состояние Adam: параметр, моменты `m`/`v` и номер шага.

Поля:

- `param` — `(:tensor :f32 :any)`
- `m` — `(:tensor :f32 :any)`
- `v` — `(:tensor :f32 :any)`
- `step` — `:fixnum`

### `linear-gradients`

```lisp
(:struct linear-gradients)
```

Градиенты линейной регрессии: `dw`, `db`, loss.

Поля:

- `dw` — `(:tensor :f32 (_ _))`
- `db` — `(:tensor :f32 (_ _))`

### `linear-model`

```lisp
(:struct linear-model)
```

Параметры линейной модели: веса и bias.

Поля:

- `w` — `(:tensor :f32 (_ _))`
- `b` — `(:tensor :f32 (_ _))`

### `momentum-state`

```lisp
(:struct momentum-state)
```

Состояние SGD с импульсом: параметр и скорость.

Поля:

- `param` — `(:tensor :f32 :any)`
- `velocity` — `(:tensor :f32 :any)`

### `momentum-init`

```lisp
(momentum-init w)
```

Создаёт состояние momentum с нулевой скоростью.

Типы: `w` : `(:tensor :f32 :any)`

### `momentum-step`

```lisp
(momentum-step st grad lr momentum)
```

Чистый шаг momentum.

Типы: `st` : `(:struct momentum-state)`, `grad` : `(:tensor :f32 :any)`, `lr` : `:flonum`, `momentum` : `:flonum`

### `momentum-param`

```lisp
(momentum-param st)
```

Текущий параметр из состояния momentum.

Типы: `st` : `(:struct momentum-state)`

### `linear-forward`

```lisp
(linear-forward x w b)
```

Линейный слой: `xW + b`.

Типы: `x` : `(:tensor :f32 (_ _))`, `w` : `(:tensor :f32 (_ _))`, `b` : `(:tensor :f32 (_ _))`

### `mlp-forward`

```lisp
(mlp-forward x w1 b1 w2 b2)
```

Двухслойный MLP: `xW1 + b1`, затем `xW2 + b2`; активация — на вызывающем.

Типы: `x` : `(:tensor :f32 (_ _))`, `w1` : `(:tensor :f32 (_ _))`, `b1` : `(:tensor :f32 (_ _))`, `w2` : `(:tensor :f32 (_ _))`, `b2` : `(:tensor :f32 (_ _))`

### `mse-loss`

```lisp
(mse-loss yhat y)
```

MSE по тензорам с broadcast.

Типы: `yhat` : `(:tensor :f32 :any)`, `y` : `(:tensor :f32 :any)`

### `squared-error`

```lisp
(squared-error pred actual)
```

Квадрат разности двух чисел.

Типы: `pred` : `:flonum`, `actual` : `:flonum`

### `sgd-step`

```lisp
(sgd-step w grad lr)
```

Чистый SGD-шаг: возвращает новый тензор.

Типы: `w` : `(:tensor :f32 (_ _))`, `grad` : `(:tensor :f32 (_ _))`, `lr` : `:flonum`

### `adam-init`

```lisp
(adam-init w)
```

Создаёт состояние Adam для тензора.

Типы: `w` : `(:tensor :f32 :any)`

### `adam-step`

```lisp
(adam-step st grad lr)
```

Чистый Adam-шаг: возвращает новое состояние.

Типы: `st` : `(:struct adam-state)`, `grad` : `(:tensor :f32 :any)`, `lr` : `:flonum`

### `adam-param`

```lisp
(adam-param st)
```

Текущий параметр из состояния Adam.

Типы: `st` : `(:struct adam-state)`

### `adam-steps`

```lisp
(adam-steps st)
```

Номер шага Adam.

Типы: `st` : `(:struct adam-state)`

### `linear-grads`

```lisp
(linear-grads x y w b)
```

Замкнутые градиенты линейной регрессии без autograd.

Типы: `x` : `(:tensor :f32 (_ _))`, `y` : `(:tensor :f32 (_ _))`, `w` : `(:tensor :f32 (_ _))`, `b` : `(:tensor :f32 (_ _))`

### `linear-regression-step`

```lisp
(linear-regression-step x y w b lr)
```

Один шаг линейной регрессии по замкнутым градиентам.

Типы: `x` : `(:tensor :f32 (_ _))`, `y` : `(:tensor :f32 (_ _))`, `w` : `(:tensor :f32 (_ _))`, `b` : `(:tensor :f32 (_ _))`, `lr` : `:flonum`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)