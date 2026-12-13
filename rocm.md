# ROCm-бэкенд

ROCm-бэкенд Qualisp — внешний `.qlsl`-пакет. Он регистрирует устройство, общается с `libamdhip64`/`libhiprtc` и исполняет тензорные операции на GPU через HIP. Это не отдельный IR и не встроенный код: пакет использует те же примитивы, что и CPU-путь.

В релизе 0.20.6 пакет поставляется как `qualisp-rocm-0.20.0.qlsl`.

## 1. Требования

- Linux x86-64.
- ROCm **6.3.3**, устройство **gfx906** (MI50 / Radeon VII).
- Библиотеки `libamdhip64.so.6` и `libhiprtc.so.6` доступны через `LD_LIBRARY_PATH`.
- Устройства `/dev/kfd` и `/dev/dri` доступны пользователю.
- Только `:f32`-тензоры.

Если видно несколько HIP-устройств, бэкенд выбирает второе видимое (индекс 1), иначе устройство 0.

## 2. Запуск

```bash
export LD_LIBRARY_PATH=/opt/rocm/lib:$LD_LIBRARY_PATH
qualisp --backend rocm --backend-package ./qualisp-rocm-0.20.0.qlsl app.qlsp
```

Эквивалентно через переменную окружения:

```bash
QUALISP_BACKEND=rocm LD_LIBRARY_PATH=/opt/rocm/lib:$LD_LIBRARY_PATH \
  qualisp --backend-package ./qualisp-rocm-0.20.0.qlsl app.qlsp
```

Пакет можно положить в каталог поиска или в lock-файл:

```bash
qualisp --backend rocm --path ./packages app.qlsp
qualisp --backend rocm --lock qualisp.lock app.qlsp
```

`--backend cpu` выбирает CPU. Без активного бэкенда `to-device` завершается ошибкой `to-device: no device backend is active`.

Python:

```python
from qualisp import Session

with Session(backend="rocm", backend_package="qualisp-rocm-0.20.0.qlsl") as ql:
    ql.eval("(to-device (zeros :f32 (2 3)))")
```

C ABI: `ql_session_set_backend(handle, "rocm")`.

## 3. Как работать с устройством

```lisp
(defvar x (zeros :f32 (2 3)))
(t-device x)        ; 0 — CPU
(defvar g (to-device x))
(t-device g)        ; 1 — внешнее устройство
(t-dtype g)         ; :F32
(device-pointer g)  ; адрес буфера на устройстве
(defvar back (to-cpu g))
```

- Обычные тензорные операции диспетчеризуются по устройству операндов.
- Смешивать CPU- и device-тензор в одной операции нельзя — `DeviceMix`; сначала перенесите оба на одно устройство.
- `to-cpu` копирует данные обратно; результат — обычный CPU-тензор.
- `defvar`, `param` и stable-тензоры не обязаны жить на устройстве; устройство — свойство конкретного тензора.

## 4. Поддерживаемые операции

| Категория | Операции |
|---|---|
| Elementwise | `+ - * /`, скалярный broadcast, `neg`, `relu`, `exp`, `log`, `tanh`, `sin`, `cos`, `sqrt`, `atan`, `abs` |
| Линейная алгебра | `matmul`, включая batched с совпадающими batch-осями |
| Формы | `transpose`, `reshape`, `t-copy!`, fill (`zeros`/`ones`) |
| Редукции | полные и осевые `tsum`, `tmean`, `tmax` |
| Softmax | `softmax`, `log-softmax` по последней оси |
| Backward | те же операции, включая редукции, softmax и matmul; маски и `ones-like` для обратного прохода |

`grad!` на устройстве работает: forward идёт на GPU, активации сохраняются, backward исполняется интерпретатором. Скомпилированные HLO-страницы всегда CPU; для графа на устройстве используйте `exec.runDevice`.

## 5. Не поддерживается

Следующие операции дают `DeviceUnsupported` и **не** откатываются на CPU:

- `t-conv2d`;
- `t-max-pool2d`, `t-avg-pool2d`;
- `t-gather`, `t-scatter-add`;
- `t-slice`;
- `ns-if`.

Это сознательное ограничение: смешивание устройств и скрытый fallback сделали бы поведение и производительность непредсказуемыми. Перенесите нужные данные на CPU через `to-cpu`, выполните операцию и верните результат на устройство.

## 6. Память и компиляция

- Каждый scope устройства выделяет память через `hipMalloc` и освобождает через `hipFree`; пула памяти устройства нет.
- hipRTC компилирует ядра при первом использовании. Кэш живёт в процессе и не сохраняется на диск, поэтому первый запуск дольше последующих.
- Компиляция ядер идёт под gfx906; другой GPU не гарантируется.
- Передача данных между CPU и GPU синхронная; асинхронных потоков и событий в API нет.

## 7. Ошибки и диагностика

| Симптом | Причина |
|---|---|
| `to-device: no device backend is active` | не передан `--backend rocm`/`--backend-package` или пакет не загрузился |
| `DeviceMix` | CPU- и device-тензоры в одной операции |
| `DeviceUnsupported` | операция не реализована на устройстве; fallback отсутствует |
| Ошибка загрузки `libamdhip64.so.6` | ROCm не в `LD_LIBRARY_PATH` |
| Ошибка hipRTC | нет прав на `/dev/kfd` или неверная архитектура |

Проверить размещение можно через `(t-device x)`, `(t-dtype x)`, `(device-pointer x)`.

## 8. Ограничения

- Только Linux и ROCm; Windows и встраиваемый рантайм не поддерживаются.
- Только `:f32`; `:f64`, `:f16`, `:u8`, `:i64` на устройстве не исполняются.
- Нет CUDA, Metal, Vulkan и других бэкендов в этом пакете.
- Нет асинхронности, нескольких потоков на устройстве и memory pool.
- Компилированные HLO-страницы остаются CPU; ускорение — через `exec.runDevice`.
- `conv2d`/pooling на GPU появятся только после реализации соответствующих ядер.

## См. также

- [Глава 11. Устройства и платформы](11-gpu)
- [Глава 6. Тензоры](06-tensors)
- [Стандартная библиотека](stdlib)
- [Главная](Home)
