---
tags: [type/decision, domain/periodos, domain/patrimonio, area/cliente]
up: "[[00-index]]"
---

# ADR 012 — El mes financiero empieza el día que cobras

**Estado**: aceptada

## Contexto

Todo lo que se ve en pantalla estaba acotado a un **mes natural**: `periodBounds()` usaba
`startOfMonth/endOfMonth` y las semanas 1-5 se calculaban por día del mes → [[periodos]].

Con la nómina entrando **en torno al día 26**, eso significa que durante unos veinticinco días el
Resumen enseña gastos sin el ingreso que los paga: **ingresos vs gastos en negativo todo el mes salvo la
última semana**, y la tasa de ahorro es ruido hasta que cobras. El dato es correcto; lo que está mal
puesto es **la frontera del periodo**.

## Decisión

1. **Un ciclo con ancla fija configurable.** `prefs.cycleStartDay` (1..28) dice el día en que empieza tu
   mes financiero. `cycleStartDay = 1` es el mes natural, o sea el comportamiento con el que nació la
   app, y es el valor por defecto.
2. **El ciclo se etiqueta por el mes en que EMPIEZA**, que es el de la nómina que lo abre. Con ancla 26,
   el ciclo `2026-07` va del 26 de julio al 25 de agosto: es "la nómina de julio" y el periodo que
   financia.
3. **El año son los doce ciclos**, no el año natural. Con ancla 26, 2026 va del 26 de enero de 2026 al
   25 de enero de 2027.
4. **El ancla atraviesa también el patrimonio.** El `month` de un cierre sigue siendo `'YYYY-MM'`, pero
   ahora abarca el ciclo. `unclassified()` recibe el ancla y la usa en su puente al mundo día.

## Alternativas descartadas

| Opción | Veredicto |
|---|---|
| **Anclarlo al movimiento real de nómina** | **Descartada.** Es lo que se pidió literalmente, y no sobrevive al diseño: el periodo pasaría a depender de los datos que contiene (editar o borrar la nómina reordena el histórico), `periodBounds` dejaría de ser pura porque necesitaría la lista de movimientos, el mes en curso no tendría fin hasta cobrar, y **las pagas extras de junio y diciembre crearían un segundo ancla** en el mismo mes. |
| **Híbrido: día fijo + snap a la nómina cercana** | **En reserva.** Cubriría el mes en que te adelantan el cobro por caer en fin de semana, pero arrastra las dos complejidades anteriores más una ventana de snap que habría que explicar. La mitigación barata es poner el ancla un par de días **antes** del cobro más temprano posible. |
| **Etiquetar por el mes en que termina** ("agosto" = 26 jul – 25 ago) | **Probada y descartada.** Es donde caen la mayoría de los días del ciclo, y tenía la ventaja técnica de que el día 1 del mes etiquetado siempre caía dentro de su ciclo, lo que dejaba funcionar el puente `${month}-01` de `unclassified()` sin tocarlo. Se descartó al usarla: "la nómina de julio" abriendo el ciclo de «agosto» no se lee bien. El coste de la vuelta atrás fue exactamente el previsto — reescribir el puente— más uno que no se había previsto: **el título de la barra deja de poder salir del mes de `selectedDate`**. |
| **Un rango "últimos 30 días" o "desde la última nómina"** | **Descartada.** Resuelve la sensación pero no el modelo: los periodos dejarían de ser comparables entre sí y el histórico no cerraría. |

## Consecuencias

- **Con ancla 1 no se mueve absolutamente nada.** Es lo que hace el cambio demostrablemente no
  destructivo, y está escrito como test: los casos que existían antes del ciclo siguen ahí, con sus
  mismos valores esperados, pasando `1` → [[testing]]
- **El título de la barra sale de `cycleOf()`, nunca del mes de `selectedDate`.** Etiquetando por el mes
  de inicio, el 15 de agosto con ancla 26 pertenece al ciclo de *julio*, y leer el mes de la fecha diría
  «agosto». Mismo motivo en el `<caption>` de la vista Semanal.
- **El puente de `unclassified()` va por `filterCycle(movements, month, anchor)`**, que filtra con
  `cycleBounds` directamente. La fecha representativa `${month}-01` ya no vale: apunta al ciclo anterior.
  Tiene test propio, porque es un fallo silencioso —cuenta de menos, no revienta—.
- **`anchor` es un parámetro obligatorio**, sin valor por defecto, en `periodBounds`, `filterPeriod`,
  `weekOfCycle`, `weeksInCycle`, `trendData`, `weeklyBreakdown` y `unclassified*`. Un default de 1
  habría dejado que una llamada nueva se quedara en silencio en el mes natural; así el compilador
  señala todas.
- **El rango 1..28 no es pereza**: es el rango de días que *todos* los meses tienen. Con 29-31 el ciclo
  de febrero no tendría inicio y habría que inventarse una regla de recorte que además rompería la
  simetría del año. `clampCycleDay()` lo impone.
- **`weekOfMonth`/`weeksInMonth` pasan a llamarse `weekOfCycle`/`weeksInCycle`** y cuentan desde el
  inicio del ciclo. Renombrarlas fue deliberado: con el ancla puesta, "semana del mes" ya no describe lo
  que hacen, y el cambio de nombre obliga a revisar cada sitio que las usaba.
- **`trendData` en modo año agrupa por ciclo y no por `getMonth()`.** Era un fallo latente: con ancla
  distinta de 1, un gasto del 28 de diciembre pertenece al ciclo de enero y se habría pintado en «dic»,
  al otro extremo del eje.
- **`currentMonth()` desaparece** en favor de `currentCycle(anchor)`. Mantener las dos habría dejado a
  mano una versión sin ancla que alguien acabaría llamando.
- **El ritual del cierre gana una instrucción**: la foto se toma con los saldos del **final del ciclo**,
  antes de que entre la nómina del siguiente. Si se toma después, el ingreso está en el saldo pero su
  movimiento pertenece ya al ciclo siguiente, y aparecería un descuadre del tamaño de una nómina todos
  los meses → [[patrimonio]] · [[009-la-foto-manda-cierre-mensual]]
- **Sin cambios de esquema.** Ni Postgres, ni el outbox, ni la versión de IndexedDB: `cycleStartDay` es
  un campo más del único registro del store `preferences`, que se completa al leer con la misma mezcla
  de defaults que ya usaba `SyncMeta` → [[preferencias]] · [[migraciones-idb]]
- **El ancla no se sincroniza**, como el resto de preferencias: cada dispositivo lleva el suyo y uno
  nuevo empieza en 1. Es coherente con [[preferencias]], y el coste es que hay que ponerlo dos veces.
- Cambiar el ancla **reinterpreta todo el histórico** al vuelo, porque nada se guarda calculado. Es una
  ventaja (no hay migración de datos) con una cara: los números de meses pasados cambian al tocarlo.

## Relacionadas

[[periodos]] · [[preferencias]] · [[calculations]] · [[patrimonio]] · [[009-la-foto-manda-cierre-mensual]] · [[ui-app]]
