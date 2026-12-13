# Стандартная библиотека: tablet

Числовая таблица с именованными колонками поверх одного 2-D `:f32`-тензора. API — структура `tablet` плюс методы, диспетчеризуемые по первому аргументу.

```lisp
(import tablet)
```

> Экспортов: **2**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Таблица

```lisp
(import tablet)
(defvar t (make-tablet (list 'age 'score)
                       (tensor ((20.0 1.0) (30.0 2.0)))))
(nrows t)                    ; => 2
(ncols t)                    ; => 2
(column-names t)             ; => (AGE SCORE)
(column t 'age)              ; => тензор (2)
(row t 1)                    ; => тензор (1 2)
(head t 1)                   ; таблица из одной строки
(where t (t-gt (column t 'age) (tensor ((25.0)))))
```

## Справочник

### `tablet`

```lisp
(:struct tablet)
```

Структура таблицы: имена колонок и 2-D `:f32`-тензор.

Поля:

- `names` — `(:list :symbol)`
- `rows` — `:fixnum`
- `cols` — `:fixnum`
- `data` — `(:tensor :f32 (_ _))`

### `make-tablet`

```lisp
(make-tablet names data)
```

Создаёт таблицу; проверяет число имён и форму данных.

Типы: `names` : `(:list :symbol)`, `data` : `(:tensor :f32 (_ _))`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)