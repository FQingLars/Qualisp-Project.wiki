# Стандартная библиотека: fs

Пути и файловые операции: склейка, разбор пути, переменные окружения, каталоги, удаление/переименование и размер файла.

```lisp
(import fs)
```

> Экспортов: **11**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Пути

```lisp
(import fs)
(path-join "data" "train.csv")   ; => "data/train.csv"
(path-dirname "data/train.csv")  ; => "data"
(path-basename "data/train.csv") ; => "train.csv"
(path-extension "train.csv")     ; => ".csv"
(path-without-extension "train.csv") ; => "train"
```

### Файлы и окружение

```lisp
(get-env "HOME")
(dir-list ".")
(create-dir "runs")
(move-path "a.txt" "b.txt")
(size-of "b.txt")
(delete-path "b.txt")
```

## Справочник

### `path-join`

```lisp
(path-join a b)
```

Склеивает два пути, не дублируя `/`.

Типы: `a` : `:string`, `b` : `:string`

### `path-dirname`

```lisp
(path-dirname path)
```

Каталог пути; для имени без `/` — `.`.

Типы: `path` : `:string`

### `path-basename`

```lisp
(path-basename path)
```

Последний компонент пути.

Типы: `path` : `:string`

### `path-extension`

```lisp
(path-extension path)
```

Расширение с точкой или `nil`.

Типы: `path` : `:string`

### `path-without-extension`

```lisp
(path-without-extension path)
```

Путь без расширения.

Типы: `path` : `:string`

### `get-env`

```lisp
(get-env name)
```

Значение переменной окружения или `nil`.

Типы: `name` : `:string`

### `dir-list`

```lisp
(dir-list path)
```

Список имён в каталоге или `nil`.

Типы: `path` : `:string`

### `create-dir`

```lisp
(create-dir path)
```

Создаёт каталог; возвращает `:bool`.

Типы: `path` : `:string`

### `delete-path`

```lisp
(delete-path path)
```

Удаляет файл или каталог; возвращает `:bool`.

Типы: `path` : `:string`

### `move-path`

```lisp
(move-path from to)
```

Переименовывает/перемещает; возвращает `:bool`.

Типы: `from` : `:string`, `to` : `:string`

### `size-of`

```lisp
(size-of path)
```

Размер файла в байтах или `nil`.

Типы: `path` : `:string`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)