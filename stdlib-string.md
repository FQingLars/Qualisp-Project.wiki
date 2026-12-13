# Стандартная библиотека: string — строковые операции

Модуль `string`. Экспортов: **11**.

Импорт:

```lisp
(import string)
```

## Экспорты

### `string-contains`

```lisp
(string-contains s sub)
```

Типы: s : :string, sub : :string.

### `string-starts-with`

```lisp
(string-starts-with s prefix)
```

Типы: s : :string, prefix : :string.

### `string-ends-with`

```lisp
(string-ends-with s suffix)
```

Типы: s : :string, suffix : :string.

### `string-repeat`

```lisp
(string-repeat s n)
```

Типы: s : :string, n : :fixnum.

### `string-blank?`

```lisp
(string-blank? s)
```

Типы: s : :string.

### `string-pad-left`

```lisp
(string-pad-left s width pad)
```

Типы: s : :string, width : :fixnum, pad : :string.

### `string-pad-right`

```lisp
(string-pad-right s width pad)
```

Типы: s : :string, width : :fixnum, pad : :string.

### `string-lines`

```lisp
(string-lines s)
```

Типы: s : :string.

### `string-words`

```lisp
(string-words s)
```

Типы: s : :string.

### `string-to-fixnum`

```lisp
(string-to-fixnum s)
```

Типы: s : :string.

### `string-capitalize`

```lisp
(string-capitalize s)
```

Типы: s : :string.

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
