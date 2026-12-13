# Стандартная библиотека: fs — пути, окружение и файлы

Модуль `fs`. Экспортов: **11**.

Импорт:

```lisp
(import fs)
```

## Экспорты

### `path-join`

```lisp
(path-join a b)
```

Типы: a : :string, b : :string.

### `path-dirname`

```lisp
(path-dirname path)
```

Типы: path : :string.

### `path-basename`

```lisp
(path-basename path)
```

Типы: path : :string.

### `path-extension`

```lisp
(path-extension path)
```

Типы: path : :string.

### `path-without-extension`

```lisp
(path-without-extension path)
```

Типы: path : :string.

### `get-env`

```lisp
(get-env name)
```

Типы: name : :string.

### `dir-list`

```lisp
(dir-list path)
```

Типы: path : :string.

### `create-dir`

```lisp
(create-dir path)
```

Типы: path : :string.

### `delete-path`

```lisp
(delete-path path)
```

Типы: path : :string.

### `move-path`

```lisp
(move-path from to)
```

Типы: from : :string, to : :string.

### `size-of`

```lisp
(size-of path)
```

Типы: path : :string.

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
