# Стандартная библиотека: json

JSON поверх `:syntax`: декодирование в списки/объекты и обратное кодирование. `null` — это `:NULL`, `true` — `t`, `false` — `nil`.

```lisp
(import json)
```

> Экспортов: **2**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Декодирование и кодирование

```lisp
(import json)
(json-decode "{\"a\":[1,true,null]}")
; => (:OBJECT ("a" . (1 t :NULL)))
(json-encode '(:OBJECT ("a" . (1 t :NULL))))
; => "{\"a\":[1,true,null]}"
(json-decode "{}")   ; => (:OBJECT)
(json-decode "[]")   ; => (:ARRAY)
```

## Справочник

### `json-decode`

```lisp
(json-decode text)
```

Разбирает JSON в `:syntax`; ошибка — `throw`.

Типы: `text` : `:string`

### `json-encode`

```lisp
(json-encode value)
```

Кодирует `:syntax`-значение в JSON-строку.

Типы: `value` : `:syntax`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)