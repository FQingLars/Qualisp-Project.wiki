# Стандартная библиотека: io

Файлы и потоки: чтение строк, запись строк, обход файла и макрос `with-file`, который закрывает дескриптор даже при `throw`.

```lisp
(import io)
```

> Экспортов: **4**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Чтение и запись

```lisp
(import io)
(write-lines "out.txt" (list "one" "two"))
(read-lines "out.txt")       ; => ("one" "two")
(with-file (f "out.txt" #\r)
  (print (read-line f))
  (print (read-line f)))
(each-line "out.txt" (lambda ((line . :string)) (print line) t))
```

## Справочник

### `read-lines`

```lisp
(read-lines path)
```

Читает файл как список строк без хвостовой пустой.

Типы: `path` : `:string`

### `write-lines`

```lisp
(write-lines path lines)
```

Записывает строки через `\n` и финальный перевод строки.

Типы: `path` : `:string`, `lines` : `(:list :string)`

### `with-file`

```lisp
(with-file spec :syntax &rest body :syntax)
```

Макрос: открывает файл, выполняет тело и закрывает дескриптор даже при `throw`.

Типы: `spec`, `:syntax`, &rest, `body`, `:syntax`

### `each-line`

```lisp
(each-line path f)
```

Обходит строки файла; функция возвращает `:bool` «продолжать».

Типы: `path` : `:string`, `f` : `(:func (:string) :bool)`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)