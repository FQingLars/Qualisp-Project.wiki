# Стандартная библиотека: string

Строковые операции, которых нет среди примитивов: поиск, префиксы/суффиксы, повтор, разбиение на строки и слова, приведение к числу, регистр и выравнивание.

```lisp
(import string)
```

> Экспортов: **11**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Поиск и повтор

```lisp
(import string)
(string-contains "neurosymbolic" "symbol")  ; => t
(string-starts-with "Qualisp" "Qual")       ; => t
(string-ends-with "model.qlsp" ".qlsp")     ; => t
(string-repeat "ab" 3)                      ; => "ababab"
```

### Разбор и регистр

```lisp
(string-lines "a\nb\n")        ; => ("a" "b")
(string-words "  один  два ")    ; => ("один" "два")
(string-to-fixnum "42")          ; => 42
(string-to-fixnum "4.2")         ; => nil
(string-capitalize "hello МИР")   ; => "Hello мир"
(string-pad-left "7" 3)          ; => "007"
```

## Справочник

### `string-contains`

```lisp
(string-contains s sub)
```

Проверяет, входит ли подстрока в строку.

Типы: `s` : `:string`, `sub` : `:string`

### `string-starts-with`

```lisp
(string-starts-with s prefix)
```

Проверяет префикс; на короткой строке `substr` не вызывается.

Типы: `s` : `:string`, `prefix` : `:string`

### `string-ends-with`

```lisp
(string-ends-with s suffix)
```

Проверяет суффикс; пустой суффикс даёт `t`.

Типы: `s` : `:string`, `suffix` : `:string`

### `string-repeat`

```lisp
(string-repeat s n)
```

Повторяет строку `n` раз; сложность пропорциональна результату.

Типы: `s` : `:string`, `n` : `:fixnum`

### `string-blank?`

```lisp
(string-blank? s)
```

Истина, если строка пустая или состоит только из пробельных символов.

Типы: `s` : `:string`

### `string-pad-left`

```lisp
(string-pad-left s width pad)
```

Дополняет строку слева до ширины `n`.

Типы: `s` : `:string`, `width` : `:fixnum`, `pad` : `:string`

### `string-pad-right`

```lisp
(string-pad-right s width pad)
```

Дополняет строку справа до ширины `n`.

Типы: `s` : `:string`, `width` : `:fixnum`, `pad` : `:string`

### `string-lines`

```lisp
(string-lines s)
```

Делит строку на строки без хвостовой пустой; результат — option-список.

Типы: `s` : `:string`

### `string-words`

```lisp
(string-words s)
```

Делит строку на слова без пустых кусков; результат — option-список.

Типы: `s` : `:string`

### `string-to-fixnum`

```lisp
(string-to-fixnum s)
```

Приводит строку к `:fixnum`; нецелое, мусор и переполнение дают `nil`.

Типы: `s` : `:string`

### `string-capitalize`

```lisp
(string-capitalize s)
```

Делает первую кодовую точку заглавной, остальные — строчными.

Типы: `s` : `:string`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)