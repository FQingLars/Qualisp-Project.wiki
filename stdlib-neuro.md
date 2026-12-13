# Стандартная библиотека: neuro

Мост из символьного терма в тензорный код. Один и тот же терм можно исполнить eagerly, превратить в `defgraph` или сверить с символическим градиентом.

```lisp
(import neuro)
```

> Экспортов: **3**. Модуль подключается лениво при первом `import`.

## Быстрый старт

### Терм в тензорный код

```lisp
(import neuro)
(defun f ((x . (:tensor :f32 (4))))
  ((term '(+ (sin x) (* x x)) '(x)) . (:tensor :f32 (4))))

(defvar c ((param (tensor (2.0))) . (:tensor :f32 (1))))
(defgraph sq ((c . (:tensor :f32 (1))) (x . (:tensor :f32 (4))))
  ((term '(tsum (* c (* x x))) '(c x)) . :flonum))
```

### Проверка терма

```lisp
(term-problem '(+ x y) '(x))   ; сообщение про y
(term->code '(+ x 1.0) '(x))    ; код над тензором
```

## Справочник

### `term`

```lisp
(term form :syntax vars :syntax)
```

Макрос: раскрывает символьный терм в тензорный код; аргументы — литералы.

Типы: `form`, `:syntax`, `vars`, `:syntax`

### `term->code`

```lisp
(term->code term vars)
```

То же, что `term`, но над значением `:syntax` в рантайме.

Типы: `term` : `:syntax`, `vars` : `:syntax`

### `term-problem`

```lisp
(term-problem term vars)
```

Возвращает первое сообщение о проблеме терма, не бросая.

Типы: `term` : `:syntax`, `vars` : `:syntax`

## См. также

- [Индекс стандартной библиотеки](stdlib)
- [Глава 15. Стандартная библиотека](15-standard-library)
- [Главная](Home)