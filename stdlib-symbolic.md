# Стандартная библиотека: symbolic — символьные вычисления

Модуль `symbolic`. Экспортов: **17**.

Импорт:

```lisp
(import symbolic)
```

## Экспорты

### `variable?`

```lisp
(variable? x)
```

Типы: x : :syntax.

### `free-of?`

```lisp
(free-of? v term)
```

Типы: v : :syntax, term : :syntax.

### `match`

```lisp
(match pattern term)
```

Типы: pattern : :syntax, term : :syntax.

### `subst`

```lisp
(subst env term)
```

Типы: env : :syntax, term : :syntax.

### `rewrite`

```lisp
(rewrite rule term)
```

Типы: rule : :syntax, term : :syntax.

### `rewrite-all`

```lisp
(rewrite-all rules term limit)
```

Типы: rules : :syntax, term : :syntax, limit : :fixnum.

### `simplify`

```lisp
(simplify term)
```

Типы: term : :syntax.

### `diff`

```lisp
(diff term var)
```

Типы: term : :syntax, var : :syntax.

### `grad`

```lisp
(grad term var)
```

Типы: term : :syntax, var : :syntax.

### `unify`

```lisp
(unify a b)
```

Типы: a : :syntax, b : :syntax.

### `derive`

```lisp
(derive facts rules limit)
```

Типы: facts : :syntax, rules : :syntax, limit : :fixnum.

### `matches`

```lisp
(matches facts pattern)
```

Типы: facts : :syntax, pattern : :syntax.

### `collect`

```lisp
(collect term)
```

Типы: term : :syntax.

### `diff-canonical`

```lisp
(diff-canonical term var)
```

Типы: term : :syntax, var : :syntax.

### `poly?`

```lisp
(poly? term var)
```

Типы: term : :syntax, var : :syntax.

### `poly-coeffs`

```lisp
(poly-coeffs term var)
```

Типы: term : :syntax, var : :syntax.

### `poly-eval`

```lisp
(poly-eval term var x)
```

Типы: term : :syntax, var : :syntax, x : :flonum.

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
