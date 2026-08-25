---
tags: [type/module, domain/periodos, area/cliente]
up: "[[00-index]]"
---

# Módulo: calculations

Toda la lógica derivada: **funciones puras, sin React y sin IndexedDB**. Es donde va la lógica nueva y
donde viven los tests.

**Fuente de verdad**: `src/calculations.ts` · tests en `src/calculations.test.ts`

## Formateadores

- `money` — `Intl.NumberFormat('es-ES', { style: 'currency', currency: 'EUR' })`.
- `percent` — porcentaje con 2 decimales. Recibe una **fracción**, así que en la UI se pasa
  `valor / 100`.

Se importan también desde [[charts]]; no dupliques formateadores nuevos por ahí.

## El ciclo

El "mes" de la app empieza el día que cobras, no el 1 → [[012-mes-financiero-anclado-al-cobro]]. El día
lo pone `prefs.cycleStartDay` (**1..28**; 1 = mes natural) y baja como parámetro `anchor` a todo lo demás.

| Función | Qué devuelve |
|---|---|
| `CYCLE_DAY_MAX` / `clampCycleDay(day)` | El tope 28 y el recorte a `1..28` (los días que **todos** los meses tienen) |
| `cycleAround(date, anchor)` | `{ start, end }` del ciclo que contiene una fecha, extremos incluidos |
| `cycleOf(date, anchor)` | La etiqueta `'yyyy-MM'` de su ciclo, **por el mes en que termina** |
| `cycleBounds(month, anchor)` | El camino inverso: los límites del ciclo con esa etiqueta |
| `currentCycle(anchor)` | El ciclo en curso |
| `rangeLabel({start, end})` | `'26 jul – 25 ago'`, con año si el ciclo cruza diciembre |

`cycleBounds` se apoya en que **el día 1 del mes etiquetado cae siempre dentro de su ciclo** para
cualquier ancla de 1 a 28: es lo que evita un caso especial para el ancla 1. Tiene test de propiedad:
`cycleBounds(cycleOf(d, a), a)` contiene `d` para cualquier fecha y cualquier ancla.

> ⚠️ **El título de una pantalla sale de `cycleOf()`, nunca del mes de `selectedDate`.** Con ancla 25 el
> 25 de agosto pertenece al ciclo de *septiembre*, y leer el mes de la fecha rotularía «agosto» sobre un
> rango que empieza en agosto → [[ui-app]]. Tiene test con ese caso exacto.

## Periodo

| Función | Qué devuelve |
|---|---|
| `periodBounds(date, mode, anchor)` | `{ start, end }` del ciclo, o del año como **los doce ciclos** |
| `filterPeriod(items, date, mode, anchor)` | Los movimientos dentro del periodo de una **fecha** |
| `filterCycle(items, month, anchor)` | Los movimientos de un ciclo dado por su **etiqueta** `'yyyy-MM'` |
| `summary(items)` | `{ income, expenses, savings, rate }` — `rate` es 0 si no hay ingresos (**nunca dividir entre cero**) |
| `weekOfCycle(date, anchor)` | Semana 1-5 **por día transcurrido del ciclo** |
| `weeksInCycle(date, anchor)` | Columnas reales del ciclo: 4 cuando dura 28 días, 5 en el resto |
| `trendData(items, date, mode, anchor)` | Serie para el gráfico: 5 semanas o 12 ciclos |

`anchor` es **obligatorio, sin default**. Es deliberado: un default de 1 dejaría que una llamada nueva se
quedara en silencio en el mes natural, y así el compilador señala todas.

`weekOfCycle` y `weeksInCycle` las comparten `trendData()` y `weeklyBreakdown()` **a propósito**: si
divergieran, el gráfico y la tabla contarían el mismo gasto en semanas distintas. → [[periodos]]

En modo año `trendData` agrupa por `cycleOf()` y no por el mes natural de la fecha: con ancla 26 un gasto
del 28 de diciembre pertenece al ciclo de enero, y `getMonth()` lo pintaría en «dic».

## `weeklyBreakdown(items, categories, date, anchor)`

El cruce gasto × semana de la vista Semanal. `items` **debe venir ya filtrado al ciclo**. Devuelve
`{ weeks, groups, weekTotals, total, income, percent }`, con `groups` = categorías de gasto y, dentro,
filas de subcategoría.

La regla que sostiene la vista: **el pie de la tabla tiene que cuadrar con el KPI de gastos**. De ahí
dos casos que no se pueden quitar:

- Los movimientos sin subcategoría (o con una que ya no existe) se agrupan en una fila
  **"Sin subcategoría"**, o el total de la categoría no cuadraría con la suma de sus filas.
- Los movimientos con `categoryId` que no resuelve se agrupan en **"Sin categoría"** al final, en vez
  de desaparecer.

Los porcentajes son sobre los **ingresos del mes** y valen `null` si no hay ingresos.

## `categoryData` y `topCategories`

`categoryData` suma el gasto por categoría, descarta los ceros y ordena de mayor a menor. Cada fila es
`{ categoryId, name, value }` — el `categoryId` viaja hasta el donut para poder colorear por identidad
de categoría en vez de por posición en el ranking (ver más abajo).
`topCategories(data, limit = CATEGORY_LIMIT)` recorta la cola agrupándola en **"Otros"**, y **conserva
el total**; la fila `'Otros'` no es una categoría real, así que lleva el `categoryId` sentinel
`OTROS_ID` (`theme.ts`) en vez del de una categoría.

El límite no es arbitrario: la rampa del donut solo distingue bien 5 tonos con garantías, y
`CATEGORY_LIMIT = theme.ramp.length`. **Ese es también el valor por defecto del parámetro**, y no un
`6` escrito a mano como antes: así tocar la rampa mueve el límite solo, sin que se puedan quedar los
dos números descuadrados. [[ui-app]] llama sin argumento.

El color lo pone `categoryPalette(ids)` (`theme.ts`) para la lista entera, no `categoryColor` porción
a porción: sigue siendo el color de la identidad de cada categoría —misma categoría, mismo color, sin
importar su puesto en el gasto del mes— pero garantizando que **dos porciones nunca comparten tono**.
El hash colisiona por fuerza con 10 categorías sobre 5 tonos, y ese era el defecto real.
→ [[design-system]]

## Patrimonio: cuentas y cierres

Un cierre vive en un **ciclo** (`'YYYY-MM'`), no en una fecha. Nada de este bloque pasa por
`filterPeriod` ni por `periodBounds`, que trabajan con días: los helpers de mes son propios. Confundir
las dos cosas es el riesgo 4 de [[patrimonio]] → [[periodos]]

La etiqueta **no cambia de forma con el ancla** —sigue siendo `'YYYY-MM'`—, solo cambia qué días abarca.
Por eso toda la aritmética de mes de aquí abajo (`shiftMonth`, `previousMonth`, `closingId`, `monthLabel`,
`netWorthSeries`…) se quedó intacta al introducir el ciclo: solo las dos funciones que cruzan al mundo
día, `unclassified` y `unclassifiedByAccount`, necesitan el ancla.

| Función | Qué devuelve |
|---|---|
| `shiftMonth(month, delta)` | El mes desplazado; el salto de año lo resuelve `date-fns` (`2026-01` → `2025-12`) |
| `previousMonth(month)` | `shiftMonth(month, -1)` |
| `monthLabel(month)` | `'marzo 2026'` para la UI |
| `closingId(accountId, month)` | El id determinista `` `${accountId}:${month}` `` |
| `latestClosings(closings, before?)` | Un cierre por cuenta: el del mes más alto **con saldo**. Con `before`, solo meses estrictamente anteriores |
| `netWorth(accounts, closings)` | Σ activos − Σ pasivos |
| `available(accounts, closings)` | El "disponible mañana": solo cuentas líquidas, con su signo |
| `monthCompleteness(accounts, closings, month)` | `{ reviewed, total }` |
| `parseAmount(raw)` | El importe tecleado, o `null` si el campo está vacío |
| `closingsByMonth(closings)` | `Map<mes, Closing[]>` en un solo recorrido |
| `netWorthSeries(accounts, closings)` | La serie del gráfico: `{ month, name, value }` por mes, con `value: null` en los meses sin cierre |
| `monthDelta(accounts, closings, month)` | `{ delta, realSavings, returns, complete }`, o `null` si no hay nada que comparar |
| `investmentReturns(accounts, closings, month)` | Lo que puso el mercado en cada cuenta de inversión |
| `unclassified(accounts, closings, movements, month, anchor)` | El descuadre del mes y sus piezas, o `null` si `monthDelta` no tiene con qué comparar |
| `unclassifiedByAccount(accounts, closings, movements, month, anchor)` | El mismo descuadre repartido por cuenta, con una fila sentinel "Sin cuenta" |
| `monthsWithoutClosing(closings, from)` | Los meses sin cierre desde `from` hacia atrás, ascendentes; `[]` si no hay histórico |

Cinco reglas que sostienen estas funciones:

- **El signo lo pone la naturaleza de la cuenta**, nunca quien teclea. Un saldo es siempre positivo y un
  pasivo se resta al agregarse. Así un pasivo tecleado en negativo —que dispararía el patrimonio— es
  imposible por diseño, sin una sola validación.
- **`balance: null` es "no revisado", y eso no es un saldo de 0.** `latestClosings` salta esos meses (cae
  al último que sí se revisó) y `netWorth` los cuenta como 0 en vez de arrastrar el mes anterior: un mes
  incompleto se ve incompleto.
- **`parseAmount('')` es `null`, no 0.** `Number('') === 0`, y ese cero acabaría en la serie histórica
  como un saldo real cada vez que te saltas una cuenta en el ritual. Es la trampa con test propio.
- **Quién entra lo decide el caller.** `netWorth` no filtra archivadas: el nivel actual le pasa solo las
  activas, y **`netWorthSeries` las quiere todas** —si no, los meses viejos perderían las cuentas que
  entonces existían y la línea daría un escalón el día que archivas una—. Σ activos y Σ pasivos no
  necesitan función: son `netWorth` con la lista ya filtrada por `nature`.
- **La identidad Δ = ahorro + rentabilidad se cumple por construcción**, no por cuidado: `realSavings` y
  `returns` son el mismo sumatorio `Σ (fin − inicio) · signo` partido en dos, según de quién fuera el
  dinero. Por eso el reparto no puede descuadrar, y por eso `monthDelta` e `investmentReturns` comparten
  la misma lista de cuentas comparables (`monthPairs`).

`available` merece una nota: **`isLiquid` hace dos trabajos con un solo interruptor**, porque suma la
corriente y resta la tarjeta (líquida y pasivo a la vez) ignorando el broker y la hipoteca. No hace falta
un segundo atributo de "exigible a corto plazo".

### La serie y el Δ: tres decisiones que no son estéticas

- **Los meses sin cierre entran como `value: null`.** Emitiendo solo los meses que existen, recharts
  uniría los extremos e **inventaría una rentabilidad que nadie ganó**; el hueco es el dato. De ahí que
  el gráfico vaya sin `connectNulls` → [[charts]]. Un mes entero vaciado (todos los saldos a `null`) es
  "sin cierre", no un patrimonio de 0. La serie va del primer al último mes **con** cierre: no se dibuja
  eje vacío por el mes en curso todavía sin cerrar.
- **`monthDelta` compara contra el mes ANTERIOR, nunca contra "el último disponible".** Comparar agosto
  con mayo llamaría rentabilidad a tres meses de ahorro. Ojo: la pista en gris del ritual **sí** usa el
  último conocido (`latestClosings(closings, month)`) — son dos semánticas distintas a propósito.
- **`complete: false` cuando una cuenta tiene saldo en exactamente uno de los dos meses.** Se queda fuera
  del reparto y hay que decirlo. La que no tiene saldo en **ninguno** de los dos (archivada hace años, o
  creada después) no participa ni ensucia el resultado: medir eso de otra forma exigiría saber cuándo
  nació y cuándo murió cada cuenta, y ese dato no existe en el modelo.

Un mes revisado a medias sí entra en la serie con lo que se revisó (`netWorth` cuenta como 0 la cuenta sin
cierre, regla de arriba). La señal de "faltan cuentas" la da el Δ, que puede calcularla sin inventarse
nada. La rentabilidad se devuelve **en euros y jamás en porcentaje** — el motivo está en la sección 5 de
[[patrimonio]].

### `unclassified`: el descuadre

```
sin clasificar = ahorro real − ahorro contable − principal amortizado de los pasivos
```

Es la primera medida de si los movimientos están completos: hasta ahora, olvidarse de 300 € de gastos
hacía que `summary()` dijera que ahorraste 300 € de más y **nada lo contradecía**. Es la funcionalidad del
módulo, no un bug → [[patrimonio]] §7

Tres decisiones que no son obvias:

- **El ahorro real se toma de `monthDelta().realSavings`, no se recalcula.** Dos cálculos paralelos de la
  misma variación acabarían divergiendo y romperían la identidad Δ = ahorro + rentabilidad. Misma razón
  por la que `monthDelta` e `investmentReturns` comparten `monthPairs`.
- **El ahorro contable es `summary(filterCycle(movements, month, anchor)).savings`**, y es la **única
  unión permitida entre el mundo mes y el mundo fecha** de todo el bloque. Los movimientos
  viven en días; el cierre, en ciclos. Tiene que ir con el **mismo ancla** que el resto de la app: si los
  movimientos se agruparan por ciclo y los cierres por mes natural, esto compararía dos ventanas distintas
  y el descuadre mentiría todos los meses → [[012-mes-financiero-anclado-al-cobro]]
- **El aportado de un pasivo resta del lado contable, no suma al real.** En un pasivo "aportado" significa
  *principal amortizado*, y la variación del saldo ya lo cuenta: sumarlo al ahorro real lo contaría dos
  veces. Lo que corrige es el lado contable, donde la cuota entera se registró como gasto cuando una parte
  era ahorro. Con el ejemplo de la sección 6 de [[patrimonio]]: **+300 sin teclearlo, 0 con él**, y esos
  300 son exactamente el principal de la hipoteca. Sale de las mismas cuentas comparables que el Δ —no de
  filtrar los cierres del mes—, porque una cuenta que no entra en el ahorro real tampoco puede corregirlo,
  y las de inversión quedan fuera (ahí `realSavings` **ya es** el aportado).

Devuelve las piezas (`realSavings`, `accountingSavings`, `liabilityContributed`) además del total, porque
la UI explica la cifra en vez de soltarla → [[ui-app]]. Y `null`, no 0, cuando no hay mes anterior.

### `unclassifiedByAccount`: el reparto

Dice cuánto y (a medias) **dónde**, nunca *qué* movimiento falta. Su razón de ser es acotar la búsqueda:
si sobran 300 €, saber en qué cuenta ayuda mucho.

**El invariante que lo sostiene, y que tiene test: las filas suman exactamente `unclassified().amount`.**
Un desglose que no cuadra con la cifra de arriba es peor que no tener desglose. De ahí tres consecuencias
que parecen arbitrarias y no lo son:

- Entra una fila por cada cuenta **comparable o con movimientos vinculados**; una cuenta sin ninguna de
  las dos cosas no aporta nada y se omite.
- La fila sentinel **"Sin cuenta"** (`accountId: null`) es `−ahorro contable de los movimientos sueltos`:
  ese dinero está en el total global y tiene que aparecer en algún sitio.
- Un `accountId` que ya no resuelve cae en esa misma fila, igual que hace `repairDanglingRefs` al subir.

Los términos por cuenta (`savingsTerm` y `correctionTerm`) los comparten `monthDelta`, `unclassified` y
`unclassifiedByAccount`. **No es factorización por gusto**: si cada uno recalculara la variación por su
cuenta, el reparto dejaría de sumar el total. Es la misma razón por la que `monthDelta` e
`investmentReturns` comparten `monthPairs`.

El reparto es **parcial y así se presenta**: mientras solo una parte de los movimientos lleve cuenta es
una ayuda de diagnóstico, y un traspaso entre cuentas propias —que el modelo no representa, sección 9 de
[[patrimonio]]— sale negativo en la de origen y positivo en la de destino. Se cancelan en el total, que es
lo que se publica.

`monthsWithoutClosing` alimenta el aviso: camina hacia atrás desde `from` y para en el último mes cerrado.
Devuelve `[]` sin ningún cierre con saldo —sin histórico no hay racha de la que avisar, y de paso es lo que
acota el bucle—, y en orden ascendente, para que el `[0]` sea el más antiguo pendiente. Los huecos
*anteriores* al último mes cerrado no salen aquí: esos ya los enseña la serie del gráfico.

## Al añadir lógica aquí

1. Que siga siendo **pura**: entra data, sale data. Nada de IndexedDB, red o React.
2. **Test en `calculations.test.ts`**, con nombre de caso en español.
3. Si es un cálculo que la UI ya hace inline (por ejemplo el filtrado de la tabla de movimientos, que
   hoy vive en `App.tsx`), traerlo aquí es una mejora, no un cambio de alcance gratuito.

Related: [[periodos]] · [[charts]] · [[ui-app]] · [[patrimonio]] · [[testing]]
