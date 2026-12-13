# Стандартная библиотека: fol — логика первого порядка

Модуль `fol`. Экспортов: **38**.

Импорт:

```lisp
(import fol)
```

## Экспорты

### `fol-sort-bool`

```lisp
(fol-sort-bool)
```

### `fol-sort-num`

```lisp
(fol-sort-num)
```

### `fol-sort-name`

```lisp
(fol-sort-name name)
```

Типы: name : :syntax.

### `fol-sort-arrow`

```lisp
(fol-sort-arrow domain codomain)
```

Типы: domain : :syntax, codomain : :syntax.

### `fol-var`

```lisp
(fol-var name)
```

Типы: name : :syntax.

### `fol-const`

```lisp
(fol-const name)
```

Типы: name : :syntax.

### `fol-app`

```lisp
(fol-app fn args)
```

Типы: fn : :syntax, args : :syntax.

### `fol-atom`

```lisp
(fol-atom pred args)
```

Типы: pred : :syntax, args : :syntax.

### `fol-not`

```lisp
(fol-not formula)
```

Типы: formula : :syntax.

### `fol-and`

```lisp
(fol-and left right)
```

Типы: left : :syntax, right : :syntax.

### `fol-or`

```lisp
(fol-or left right)
```

Типы: left : :syntax, right : :syntax.

### `fol-implies`

```lisp
(fol-implies left right)
```

Типы: left : :syntax, right : :syntax.

### `fol-forall`

```lisp
(fol-forall name sort body)
```

Типы: name : :syntax, sort : :syntax, body : :syntax.

### `fol-exists`

```lisp
(fol-exists name sort body)
```

Типы: name : :syntax, sort : :syntax, body : :syntax.

### `fol-tag?`

```lisp
(fol-tag? value tag)
```

Типы: value : :syntax, tag : :symbol.

### `fol-var?`

```lisp
(fol-var? value)
```

Типы: value : :syntax.

### `fol-const?`

```lisp
(fol-const? value)
```

Типы: value : :syntax.

### `fol-app?`

```lisp
(fol-app? value)
```

Типы: value : :syntax.

### `fol-atom?`

```lisp
(fol-atom? value)
```

Типы: value : :syntax.

### `fol-var-name`

```lisp
(fol-var-name value)
```

Типы: value : :syntax.

### `fol-app-fn`

```lisp
(fol-app-fn value)
```

Типы: value : :syntax.

### `fol-app-args`

```lisp
(fol-app-args value)
```

Типы: value : :syntax.

### `fol-atom-pred`

```lisp
(fol-atom-pred value)
```

Типы: value : :syntax.

### `fol-atom-args`

```lisp
(fol-atom-args value)
```

Типы: value : :syntax.

### `fol-quant-name`

```lisp
(fol-quant-name value)
```

Типы: value : :syntax.

### `fol-quant-sort`

```lisp
(fol-quant-sort value)
```

Типы: value : :syntax.

### `fol-quant-body`

```lisp
(fol-quant-body value)
```

Типы: value : :syntax.

### `fol-member?`

```lisp
(fol-member? x xs)
```

Типы: x : :syntax, xs : :syntax.

### `fol-union`

```lisp
(fol-union left right)
```

Типы: left : :syntax, right : :syntax.

### `fol-remove`

```lisp
(fol-remove x xs)
```

Типы: x : :syntax, xs : :syntax.

### `fol-free-term`

```lisp
(fol-free-term term)
```

Типы: term : :syntax.

### `fol-free-terms`

```lisp
(fol-free-terms terms)
```

Типы: terms : :syntax.

### `fol-free`

```lisp
(fol-free formula)
```

Типы: formula : :syntax.

### `fol-subst-term`

```lisp
(fol-subst-term term name replacement)
```

Типы: term : :syntax, name : :syntax, replacement : :syntax.

### `fol-subst-terms`

```lisp
(fol-subst-terms terms name replacement)
```

Типы: terms : :syntax, name : :syntax, replacement : :syntax.

### `fol-subst`

```lisp
(fol-subst formula name replacement)
```

Типы: formula : :syntax, name : :syntax, replacement : :syntax.

### `fol-subst-binary`

```lisp
(fol-subst-binary formula name replacement)
```

Типы: formula : :syntax, name : :syntax, replacement : :syntax.

### `fol-subst-quant`

```lisp
(fol-subst-quant formula name replacement)
```

Типы: formula : :syntax, name : :syntax, replacement : :syntax.

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
