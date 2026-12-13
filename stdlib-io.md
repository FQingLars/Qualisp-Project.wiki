# Стандартная библиотека: io — файлы и потоки

Модуль `io`. Экспортов: **4**.

Импорт:

```lisp
(import io)
```

## Экспорты

### `read-lines`

```lisp
(read-lines path)
```

Типы: path : :string.

### `write-lines`

```lisp
(write-lines path lines)
```

Типы: path : :string, lines : (:list :string).

### `with-file`

```lisp
(with-file spec :syntax body :syntax)
```

Макрос.

### `each-line`

```lisp
(each-line path f)
```

Типы: path : :string, f : (:func (:string) :bool).

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
