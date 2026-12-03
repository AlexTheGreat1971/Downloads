# Source analysis — 2.8.610

## 1. Run-out policy: точное место

Файл: `src/ThreadBuilder.cs`.

В районе строк **6083–6093**:

```csharp
bool startSh = t.StartIsShoulder && offset <= 1e-6;
bool endSh = t.EndIsShoulder && p.FullLength;
bool smoothEnd = p.Smooth && (!p.FullLength || endSh);
bool smoothStart = p.Smooth && offset > 1e-6 && !startSh;
```

Это объясняет, почему 2.8.610 не обеспечивает требуемые сбеги в обычном полном внутреннем цилиндре:

- `offset=0` делает `smoothStart=false` независимо от того, является ли плоский торец свободным;
- `FullLength=true` делает `smoothEnd=false`, если `endSh=false`;
- если один торец распознан как shoulder, может появиться односторонний runout, но политика не обеспечивает оба конца.

Следующий расчёт axial range около строк 6110–6122 использует эти флаги:

```csharp
double runLen = Math.Min(p.RunSteps * pitch, 0.45 * length);
double threadStart = offset;
double threadEnd = offset + length;
double smoothEndZ = endSh ? threadEnd - xwHalf0 * 1.02 : threadEnd;
...
double mainStartBase = smoothStart ? threadStart + runLen : ...;
double mainEnd = smoothEnd ? smoothEndZ - runLen : threadEnd + post;
```

Нельзя исправлять только две строки flags и не проверять согласованность `mainStartBase`, `mainEnd`, `phaseOrigin`, `endZ`, `smoothEndZ`, `threadStart`, `threadEnd` и start/end direction. Main Coil должен стыковаться с run-out loft по одной и той же осевой координате и фазе.

## 2. Run-out geometry implementation

- `AddLoftRunout` находится примерно в районе строки 8985.
- `AddSegmentedRunoutCoil` — около 9306; это fallback при отказе Loft.
- `AddRunout` — около 9410.
- Runout calls для конца и начала — примерно 9440–9465.
- Внутри `AddLoftRunout` задаются `sectionsPerTurn`, `sectionCount`, phase sign, profile coordinate loops и далее отдельные WorkPlane/Sketch/Profile для Loft-сечений.

При исследовании считать фактическое количество created COM objects и timings. В 2.8.638 именно эта схема с двумя Loft оказалась дорогой. Не оптимизировать только `Loft.Add`: диагностика 2.8.638 показывает, что большая часть времени тратится до `Loft.Add`, на подготовку WorkPlane/Sketch/Profile.

### Гипотеза ориентации, которую следует проверить

В `AddLoftRunout` phase sign вычисляется как `p.RightHand ? 1.0 : -1.0`. Основной Coil на ранних этапах отдельно меняет ориентацию при `reverseSurfaceStartHand`. Это может означать, что Loft использует другую фазовую конвенцию, чем основной Coil, особенно при выборе максимального axial end. Это не доказанная первопричина, но хороший адресный кандидат для сравнения section vertices с Coil start frame.

## 3. Radial trim pipeline

Основные ориентиры в `ThreadBuilder.cs`:

- `CollectSurfaceTrimFaces` — около строки 1453;
- `TrimJoinedRingBody` — около 6523;
- `BuildSideProbePoints` — около 6722;
- `MatchesTrimProbeClassification` — около 7854;
- создание и проверка keep/remove witnesses около 8149–8469;
- обрезка и join подготовительного кольца около 8584.

`MatchesTrimProbeClassification` в 2.8.610 проверяет каждую keep point как содержащуюся в результате и каждую remove point как отсутствующую. Это строгий контракт; не следует менять на процентное/голосовательное правило без доказательства.

## 4. Диагностика, которую добавить до изменения алгоритма

Для каждого соседнего B-Rep surface/loop фиксировать:

- source face identity, surface type, loop identity, adjacent edge identity;
- направление исходной/импортированной поверхности, parameter reversal, orientation normal;
- исходные boundary seed coordinates;
- для каждой keep/remove witness: исходный seed, radial band, offset, signed distance, локальная normal, результат containment before/after, расстояние до face boundary;
- какой именно builder path создал witness: exact radial intersection, local tangent fallback или другое;
- реальные bounded roots, удалённые remote roots, root residuals;
- TrimSolid side flag, input/output body identity, IsSolid, topology counts, volume, range box;
- итоговую классификацию каждого witness и причину отбраковки.

Обязательно коррелировать summary-поля с реальным методом построения probes: если сверху `curvedProbeMethod=exact-radial-cylinder-intersection`, а в `keepProbe` написано `method=local-tangent-fallback`, это противоречие должно стать явным предупреждением/ошибкой аудита, а не теряться в длинном логе.

## 5. Source baseline policy

Никакой код 2.8.611–2.8.638 не включён в эту копию. Разница `ThreadBuilder.cs` между 2.8.610 и 2.8.638 сохранена в `evidence/ThreadBuilder-610-to-638.diff`. Использовать её только как forensic reference; не считать её рекомендацией к cherry-pick.
