# Стандартная библиотека: symbolic

Термы, сопоставление с образцом, переписывание, унификация и простые CAS-операции. Терм — обычное S-выражение `:syntax`, без отдельного AST.

```lisp
(import symbolic)
```

> Экспортов: **17**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Сопоставление и подстановка

```lisp
(import symbolic)
(match '(+ ?x 1) '(+ y 1))       ; окружение ((?x . y))
(subst '((?x . y)) '(* ?x ?x))   ; => (* y y)
(rewrite '((+ ?x 0) ?x) '(+ a 0)) ; => a
(simplify '(* 1 (+ x 0)))        ; => x
```

### Производная и полином

```lisp
(diff '(* x x) 'x)       ; => (+ x x)
(diff '(^ x 2) 'x)      ; => (* 2 x)
(collect '(+ (* x x) (* 2 x))) ; нормальная форма
(diff-canonical '(* x x) 'x)   ; => (* 2 x)
(poly-eval '(+ (* 2 x) 1) 'x 3.0) ; => 7.0
```

### Унификация и вывод

```lisp
(unify '(f ?x) '(f a))    ; => ((?x . a))
(derive facts rules 100)    ; новые факты
```

## Справочник

### `variable?`

```lisp
(variable? x)
```

Истина, если символ начинается с `?`.

Типы: `x` : `:syntax`

### `free-of?`

```lisp
(free-of? v term)
```

Проверяет, что переменная не входит в терм.

Типы: `v` : `:syntax`, `term` : `:syntax`

### `match`

```lisp
(match pattern term)
```

Сопоставляет образец с термом; возвращает окружение или `nil`.

Типы: `pattern` : `:syntax`, `term` : `:syntax`

### `subst`

```lisp
(subst env term)
```

Подставляет окружение в терм.

Типы: `env` : `:syntax`, `term` : `:syntax`

### `rewrite`

```lisp
(rewrite rule term)
```

Одно переписывание сверху вниз по правилу.

Типы: `rule` : `:syntax`, `term` : `:syntax`

### `rewrite-all`

```lisp
(rewrite-all rules term limit)
```

Переписывает до неподвижной точки или лимита.

Типы: `rules` : `:syntax`, `term` : `:syntax`, `limit` : `:fixnum`

### `simplify`

```lisp
(simplify term)
```

Сворачивает константы и тождества `+0`, `*1`, `*0`, `^1`, `^0`.

Типы: `term` : `:syntax`

### `diff`

```lisp
(diff term var)
```

Символическая производная по переменной.

Типы: `term` : `:syntax`, `var` : `:syntax`

### `grad`

```lisp
(grad term var)
```

Градиент терма: список частных производных по переменным.

Типы: `term` : `:syntax`, `var` : `:syntax`

### `unify`

```lisp
(unify a b)
```

Двусторонняя унификация с occurs-check.

Типы: `a` : `:syntax`, `b` : `:syntax`

### `derive`

```lisp
(derive facts rules limit)
```

Прямой вывод по фактам и правилам.

Типы: `facts` : `:syntax`, `rules` : `:syntax`, `limit` : `:fixnum`

### `matches`

```lisp
(matches facts pattern)
```

Все окружения, в которых образец совпадает с фактами.

Типы: `facts` : `:syntax`, `pattern` : `:syntax`

### `collect`

```lisp
(collect term)
```

Приводит терм к сумме мономов.

Типы: `term` : `:syntax`

### `diff-canonical`

```lisp
(diff-canonical term var)
```

`diff` с последующим `collect`.

Типы: `term` : `:syntax`, `var` : `:syntax`

### `poly?`

```lisp
(poly? term var)
```

Проверяет, что терм — полином по переменной.

Типы: `term` : `:syntax`, `var` : `:syntax`

### `poly-coeffs`

```lisp
(poly-coeffs term var)
```

Коэффициенты полинома от степени 0.

Типы: `term` : `:syntax`, `var` : `:syntax`

### `poly-eval`

```lisp
(poly-eval term var x)
```

Вычисляет полином в точке.

Типы: `term` : `:syntax`, `var` : `:syntax`, `x` : `:flonum`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)