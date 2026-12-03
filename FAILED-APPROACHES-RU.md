# Неудачные подходы и история регрессий — не повторять без нового доказательства

Этот документ агрегирует пользовательские результаты веток после выбранной базы 2.8.610. Нумерация `Metadata/Policy PASS` сама по себе не означает прогресс в геометрии резьбы: этот suite в основном подтверждает исходные контракты/политики.

## 1. Версии 2.8.598–2.8.610: внутренние boundary/TrimSolid исследования

- WorkSurface probe в 2.8.598/599: пять внутренних boundary сценариев падали непосредственно на `SplitFeatures.TrimSolid` с COM E_FAIL. Внешние SB05 и GOST regression controls проходили.
- Resolver точного WorkSurface владельца по COM identity в 2.8.599 не устранил пять failures. Это полезный ownership safeguard, но не достаточная причина/фикс геометрии.
- Диагностический snapshot TrimSolid в 2.8.600 помог отделить COM failure от mismatch splitter/host body, но был диагностикой, а не фикс-алгоритмом.
- Аналитическая WorkPlane с opposite-side retry и пересозданием consumed plane в 2.8.601 не решила все cases. На SB01/full SB03 сохранялись противоположные witnesses; partial SB03 оставался непроверенным.
- Исправление anchoring planar witnesses к radial station в 2.8.602 — конкретная ошибка координат, но не универсальный путь для криволинейных/radial boundaries.
- Более гибкое planar anchor coverage в 2.8.604 было основано на bounded-face geometry (80% eligible sectors, минимум две radial bands); downstream TrimSolid/keep-remove/volume/B-rep checks остались строгими. Нельзя трактовать его как разрешение снижать общие thresholds.
- Metadata owner/WorkPoint lifecycle в 2.8.606–608 устранял отдельные COM metadata проблемы после trim, но не означал, что сам boundary trim стал корректным.
- 2.8.610 закрыла source/audit runner contracts и перешла FULL_CONTROL 216/216 PASS, однако radial-hole thread не заработал.

**Вывод:** не начинать снова с предположения «WorkSurface выбран неправильно», не считать новый WorkPlane retry общим решением, не менять TrimSolid polarity вслепую. Возвращаться к ним можно только при наличии нового воспроизводимого факта о текущем точном tool/body identity или geometric side.

## 2. Пользовательская последовательность 2.8.611–2.8.637

| Версия | Пользовательский результат | Что это означает |
|---|---|---|
| 2.8.611 | Build PASS; Metadata/Policy 818; Focused 45/0; radial thread всё ещё не строится | Базовая проблема сохранилась после метаданных/audit. |
| 2.8.612 | Metadata 821; подготовительное кольцо создалось, но исходное отверстие сместилось вбок | Неприемлемое повреждение исходной геометрии. |
| 2.8.613 | Metadata 822; то же смещение отверстия | Повтор не исправил geometry side effect. |
| 2.8.614 | Metadata 823; стало хуже, перестало строиться даже ранее работавшее; кольцо разрезано, отверстие смещено | Регрессия host body. |
| 2.8.615 | Build FAIL; Metadata 822 FAIL=1 `SURFACE-BOUNDARY-COIL-LOFT-AND-RING-CUTTERS...` | Кандидат не собирается/не проходит policy; не базироваться. |
| 2.8.616 | Metadata 823; смещения уже нет, но резьба отсутствует | Исправление side effect не решило build thread. |
| 2.8.617–620 | Metadata 823/823/824/825; по-прежнему отсутствует или нестабильна; 2.8.619 иногда строила, но runout плохой; после Cancel и отключения chamfer снова не строилось | Нестабильное поведение, слишком много переменных, нет надёжного результата. |
| 2.8.621 | Compile failure: `ThreadBuilder.cs(6511,54)`, `SurfaceBody.Volume[double]` вызван как метод | Ошибка кода; runtime не рассматривать. |
| 2.8.622 | Metadata 825 PASS, radial проблема сохраняется; FULL_CONTROL 132 PASS / 84 FAIL | Резкая регрессия полной контрольной матрицы. |
| 2.8.623–624 | Metadata 827, проблема сохраняется | Не закрыли radial path. |
| 2.8.625 | На одной чистой детали radial thread построился первым, затем inner thread отказал; после Undo — inner строится, radial нет; в другом сценарии зависли голубые профили сбега в воздухе | Взаимозависимость и неочищенные временные объекты. Нужен lifecycle/rollback analysis. |
| 2.8.627 | Build FAIL; Metadata 826 FAIL=1 `SURFACE-DOMAIN-CUT-REQUIRES-LOCAL-AND-GLOBAL-VOLUME-PROOFS` | Нарушен обязательный геометрический контракт. |
| 2.8.628 | Build FAIL; Metadata 827 FAIL=1 `SURFACE-BODY-VOLUME-READS...` | Ошибка доступа/чтения геометрии. |
| 2.8.629 | Build PASS; Metadata 828, но внутренние отверстия больше не строят резьбу | Регрессия в supported internal behavior. |
| 2.8.630 | Build FAIL; Metadata 828 FAIL=1 `PREPARATORY-TRIMS...` | Не прошёл policy gate. |
| 2.8.631–632 | Build PASS; Metadata 829/830, но пользователь не наблюдал прогресса по задаче | Рост тестовых счётчиков не равен решению. |
| 2.8.633 | Build PASS; Metadata 831; конические/сферические поверхности работают, внутренние и радиальные цилиндрические — нет | Узкий частичный success, нужный cylindrical issue открыт. |
| 2.8.634 | Build FAIL; Metadata/Policy failure `RUNOUT-LOFT-AND-SEGMENTED-HELPERS-ARE-HIDDEN` | Скрытие helper geometry/metadata policy не выдержано. |
| 2.8.635 | Build PASS; Metadata 829; radial всё ещё fail; inner cylinder после radial hole fail; без radial hole inner thread строится без плавного start runout; изменился label UI «Количество заходов» на «Отступ от ребра»; построение медленнее | UI regression и runout defect, наряду с radial. |
| 2.8.636 | Build PASS; Metadata 832; пользователь сообщил, что резьба вообще не строится | Полная функциональная регрессия, не использовать. |
| 2.8.637 | Build PASS; Metadata 835; radial всё ещё fail; простой inner cylinder строит thread, но не имеет плавного runout в начале и конце | Лучший из поздних probes, но ключевые геометрические дефекты остались. |

Дополнительные инженерные выводы для поздних radial экспериментов:

- В ряде случаев диагностика показывает, что радиальная цилиндрическая boundary маска распознана, но отказ всё равно возникает на подготовительном ring trim до основного Coil.
- Нельзя лечить mismatch одной сменой `RemovePositiveSide` без локальных witnesses.
- Нельзя принимать ring только по объёму: оставшаяся/вырезанная геометрия может быть неверной при plausibly changing volume.
- Нельзя ослаблять 100% keep/remove classification до произвольного процента; сначала нужен чёткий способ отличить boundary-tolerance points от действительно неверной классификации.
- Нельзя жертвовать Undo/rollback и чистотой helper features ради того, чтобы один из двух thread builds случайно прошёл.

## 3. 2.8.638: run-out experiment — не переносить в 2.8.610 как готовый фикс

Пользователь сообщил для 2.8.638:

- Build PASS;
- Standard Geometry 294/0/0;
- Metadata/Policy 822/0/0;
- внутренний цилиндр с плоскими торцами: плавных сбегов всё равно нет;
- прочие резьбы строились больше минуты, ранее обычно 5–10 секунд.

В diagnostic log для одного M45×1.5 internal full-length case policy выставил `smoothStart=True`, `smoothEnd=True`; созданы два Loft. Но итоговое пользовательское наблюдение — сбегов не видно. Один лог: общее время 51.7 s, два Loft вместе около 23.9 s. Другой: Rd16×1/8" — 109.0 s, два Loft вместе около 46.0 s. Подробности см. evidence extract.

В `ThreadBuilder-610-to-638.diff` видны ключевые changes:

- заменить простые smoothStart/smoothEnd flags на `ThreadRunoutBoundaryPolicy.Resolve`;
- изменить основной Coil start через `ResolveMainCoilStart`;
- добавить `ProtectShoulderTermination` для Loft.

Этот change set не дал требуемого геометрического результата и сопровождался существенной потерей производительности. Не cherry-pick его без независимой реконструкции и реального B-Rep доказательства.

## 4. Ложные выводы, которых нельзя делать

1. `Build PASS` + `Metadata PASS` не означает, что radial hole thread построится.
2. `Runtime Audit 216/216 PASS` не означает, что ненормативный radial-hole reproducer был в suite.
3. `smoothStart=True`/`smoothEnd=True` не означает, что оба перехода геометрически существуют.
4. Наличие Loft/Coil features не означает, что итоговое тело корректно и без висящих профилей.
5. Повышение Metadata/Policy count не означает улучшение geometry.
6. Одна успешная radial попытка на одной детали не закрывает issue, если после неё отказывает inner cylinder, Undo меняет результат или остаются temporary profiles.
7. Более строгий аудит не заменяет ручную модельную приёмку; но и fail-closed gate нельзя снимать ради зелёного отчёта.
