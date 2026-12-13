# Стандартная библиотека: tablet — таблица данных

Модуль `tablet`. Экспортов: **2**.

Импорт:

```lisp
(import tablet)
```

## Экспорты

### `tablet`

```lisp
(tablet names rows cols data)
```

Конструктор структуры.

Поля: names : (:list :symbol), rows : :fixnum, cols : :fixnum, data : (:tensor :f32 (_ _)).

### `make-tablet`

```lisp
(make-tablet names data)
```

Типы: names : (:list :symbol), data : (:tensor :f32 (_ _)).

## См. также

- [Стандартная библиотека](stdlib)
- [Главная](Home)
