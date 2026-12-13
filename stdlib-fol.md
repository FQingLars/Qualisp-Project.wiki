# Стандартная библиотека: fol

Логика первого порядка как `:syntax`: сорта, термы, формулы, свободные переменные и capture-avoiding подстановка. Решателя и доказателя нет.

```lisp
(import fol)
```

> Экспортов: **38**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Формула

```lisp
(import fol)
(defvar x (fol-var 'x))
(defvar s (fol-sort-num))
(defvar p (fol-atom '> (list x (fol-const 0))))
(fol-free (fol-forall 'x s p))  ; => nil
(fol-subst (fol-forall 'x s p) 'y (fol-const 1))
```

### Свободные переменные

```lisp
(defvar x (fol-var 'x))
(defvar p (fol-atom '> (list x (fol-const 0))))
(fol-free (fol-and p (fol-not p))) ; => (x)
(fol-var? x)      ; => t
(fol-atom-pred p) ; => >
(fol-atom-args p) ; => (x 0)
```

## Справочник

### `fol-sort-bool`

```lisp
(fol-sort-bool)
```

Сорт Bool.

### `fol-sort-num`

```lisp
(fol-sort-num)
```

Сорт Num.

### `fol-sort-name`

```lisp
(fol-sort-name name)
```

Именованный сорт.

Типы: `name` : `:syntax`

### `fol-sort-arrow`

```lisp
(fol-sort-arrow domain codomain)
```

Функциональный сорт `domain -> codomain`.

Типы: `domain` : `:syntax`, `codomain` : `:syntax`

### `fol-var`

```lisp
(fol-var name)
```

Терм-переменная.

Типы: `name` : `:syntax`

### `fol-const`

```lisp
(fol-const name)
```

Терм-константа.

Типы: `name` : `:syntax`

### `fol-app`

```lisp
(fol-app fn args)
```

Применение функции к аргументам.

Типы: `fn` : `:syntax`, `args` : `:syntax`

### `fol-atom`

```lisp
(fol-atom pred args)
```

Атомарная формула.

Типы: `pred` : `:syntax`, `args` : `:syntax`

### `fol-not`

```lisp
(fol-not formula)
```

Отрицание формулы.

Типы: `formula` : `:syntax`

### `fol-and`

```lisp
(fol-and left right)
```

Конъюнкция.

Типы: `left` : `:syntax`, `right` : `:syntax`

### `fol-or`

```lisp
(fol-or left right)
```

Дизъюнкция.

Типы: `left` : `:syntax`, `right` : `:syntax`

### `fol-implies`

```lisp
(fol-implies left right)
```

Импликация.

Типы: `left` : `:syntax`, `right` : `:syntax`

### `fol-forall`

```lisp
(fol-forall name sort body)
```

Квантор всеобщности.

Типы: `name` : `:syntax`, `sort` : `:syntax`, `body` : `:syntax`

### `fol-exists`

```lisp
(fol-exists name sort body)
```

Квантор существования.

Типы: `name` : `:syntax`, `sort` : `:syntax`, `body` : `:syntax`

### `fol-tag?`

```lisp
(fol-tag? value tag)
```

Проверяет тег FOL-значения.

Типы: `value` : `:syntax`, `tag` : `:symbol`

### `fol-var?`

```lisp
(fol-var? value)
```

Предикат переменной.

Типы: `value` : `:syntax`

### `fol-const?`

```lisp
(fol-const? value)
```

Предикат константы.

Типы: `value` : `:syntax`

### `fol-app?`

```lisp
(fol-app? value)
```

Предикат применения функции.

Типы: `value` : `:syntax`

### `fol-atom?`

```lisp
(fol-atom? value)
```

Предикат атомарной формулы.

Типы: `value` : `:syntax`

### `fol-var-name`

```lisp
(fol-var-name value)
```

Имя переменной.

Типы: `value` : `:syntax`

### `fol-app-fn`

```lisp
(fol-app-fn value)
```

Функция применения.

Типы: `value` : `:syntax`

### `fol-app-args`

```lisp
(fol-app-args value)
```

Аргументы применения.

Типы: `value` : `:syntax`

### `fol-atom-pred`

```lisp
(fol-atom-pred value)
```

Предикат атома.

Типы: `value` : `:syntax`

### `fol-atom-args`

```lisp
(fol-atom-args value)
```

Аргументы атома.

Типы: `value` : `:syntax`

### `fol-quant-name`

```lisp
(fol-quant-name value)
```

Имя квантора.

Типы: `value` : `:syntax`

### `fol-quant-sort`

```lisp
(fol-quant-sort value)
```

Сорт квантора.

Типы: `value` : `:syntax`

### `fol-quant-body`

```lisp
(fol-quant-body value)
```

Тело квантора.

Типы: `value` : `:syntax`

### `fol-member?`

```lisp
(fol-member? x xs)
```

Проверяет вхождение в список.

Типы: `x` : `:syntax`, `xs` : `:syntax`

### `fol-union`

```lisp
(fol-union left right)
```

Объединение списков.

Типы: `left` : `:syntax`, `right` : `:syntax`

### `fol-remove`

```lisp
(fol-remove x xs)
```

Удаляет элемент из списка.

Типы: `x` : `:syntax`, `xs` : `:syntax`

### `fol-free-term`

```lisp
(fol-free-term term)
```

Свободные переменные терма.

Типы: `term` : `:syntax`

### `fol-free-terms`

```lisp
(fol-free-terms terms)
```

Свободные переменные списка термов.

Типы: `terms` : `:syntax`

### `fol-free`

```lisp
(fol-free formula)
```

Свободные переменные формулы.

Типы: `formula` : `:syntax`

### `fol-subst-term`

```lisp
(fol-subst-term term name replacement)
```

Подстановка в терм.

Типы: `term` : `:syntax`, `name` : `:syntax`, `replacement` : `:syntax`

### `fol-subst-terms`

```lisp
(fol-subst-terms terms name replacement)
```

Подстановка в список термов.

Типы: `terms` : `:syntax`, `name` : `:syntax`, `replacement` : `:syntax`

### `fol-subst`

```lisp
(fol-subst formula name replacement)
```

Capture-avoiding подстановка в формулу.

Типы: `formula` : `:syntax`, `name` : `:syntax`, `replacement` : `:syntax`

### `fol-subst-binary`

```lisp
(fol-subst-binary formula name replacement)
```

Подстановка в бинарную формулу.

Типы: `formula` : `:syntax`, `name` : `:syntax`, `replacement` : `:syntax`

### `fol-subst-quant`

```lisp
(fol-subst-quant formula name replacement)
```

Подстановка под квантором с переименованием.

Типы: `formula` : `:syntax`, `name` : `:syntax`, `replacement` : `:syntax`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)