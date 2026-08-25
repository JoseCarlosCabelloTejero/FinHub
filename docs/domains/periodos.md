---
tags: [type/domain, domain/periodos]
up: "[[00-index]]"
---

# Dominio: periodos, ciclos y semanas

Todo lo que se ve en pantalla está acotado a un **periodo**: un ciclo o un año. Lo define `prefs`
(`periodMode` + `selectedDate` + `cycleStartDay`) → [[preferencias]].

**Fuente de verdad**: `src/calculations.ts` · `PeriodBar` y `Weekly` en `src/App.tsx`

## El ciclo: el mes de la app no es el del calendario

El "mes" empieza el día que cobras, no el 1. Con la nómina a final de mes, un mes natural enseña gastos
sin el ingreso que los paga hasta la última semana. El porqué y las alternativas descartadas están en
[[012-mes-financiero-anclado-al-cobro]].

- `prefs.cycleStartDay` (**1..28**) es el ancla. **1 = mes natural**, y es el valor por defecto: con él
  todo este documento se lee como se leía antes de que el ciclo existiera.
- `cycleAround(date, anchor)` da los límites del ciclo que contiene una fecha, **ambos extremos
  incluidos**. `filterPeriod()` filtra con `isWithinInterval` sobre ellos.
- `cycleOf(date, anchor)` da la etiqueta `'yyyy-MM'` del ciclo de una fecha, y `cycleBounds(month,
  anchor)` hace el camino inverso.
- **El ciclo se etiqueta por el mes en que TERMINA**, que es donde se gasta ese dinero. Con ancla 25, el
  ciclo `2026-09` va del 25 de agosto al 24 de septiembre: **el rango empieza el mes anterior al que lo
  titula**, y así es como se lee en pantalla.

> ⚠️ **El título de una pantalla sale de `cycleOf(selectedDate, anchor)`, nunca del mes de
> `selectedDate`.** El 25 de agosto con ancla 25 pertenece al ciclo de *septiembre*; leer el mes de la
> fecha rotularía «agosto» sobre un rango que empieza en agosto, que es justo la confusión que el ciclo
> viene a quitar. Aplica a la `PeriodBar`, al `<caption>` de la tabla semanal y a la barra de
> `Patrimonio`. Tiene test.

La propiedad que lo sostiene: **el día 1 del mes etiquetado cae siempre dentro de su ciclo**, sea cual
sea el ancla de 1 a 28 —con ancla 25, el 1 de septiembre está en `[25 ago, 24 sep]`—. Es lo que evita un
caso especial para el ancla 1. Aun así, para los movimientos de un ciclo dado por su etiqueta se usa
**`filterCycle(items, month, anchor)`** y no una fecha representativa: el puente no debe depender de una
propiedad sutil → [[calculations]]

El rango 1..28 es el de los días que *todos* los meses tienen: con 29-31, el ciclo de febrero no tendría
inicio. `clampCycleDay()` lo impone y la `PeriodBar` no deja teclear fuera.

## El año son los doce ciclos

`periodBounds(date, 'year', anchor)` va del inicio del ciclo `YYYY-01` al final del `YYYY-12`. Con ancla
26, 2026 va del **26 de diciembre de 2025 al 25 de diciembre de 2026**.

No es cosmética: si el año fuera el natural, la suma de los doce meses dejaría de cuadrar con el total
del año y el mismo gasto entraría o no según la vista. Hay test de esa suma.

## Las semanas 1-5 son del ciclo, no del calendario

Se calculan **por día transcurrido desde el inicio del ciclo**: los siete primeros días del ciclo son la
S1. Con ancla 1 eso coincide exactamente con el día del mes, que es como nacieron:

| Días del ciclo | Semana |
|---|---|
| 1-7 | 1 |
| 8-14 | 2 |
| 15-21 | 3 |
| 22-28 | 4 |
| 29-31 | 5 |

```ts
weekOfCycle = Math.min(Math.ceil((días desde el inicio del ciclo + 1) / 7), 5)
```

- Es una decisión de producto: "la primera semana" en un presupuesto personal significa "los primeros
  siete días", no "la semana ISO que cruza el periodo anterior".
- `weeksInCycle()` devuelve las columnas que el ciclo **realmente** tiene: **4** cuando dura 28 días,
  **5** en el resto.
- ⚠️ **`weekOfCycle` y `weeksInCycle` las comparten `trendData()` y `weeklyBreakdown()` a propósito.** Si
  divergieran, el gráfico y la tabla contarían el mismo gasto en semanas distintas. Cualquier vista nueva
  por semanas debe reutilizarlas, no reimplementarlas.

## La vista Semanal ignora `periodMode`

`Weekly` siempre filtra **por ciclo**, pase lo que pase con `prefs.periodMode`: navegar ahí no debe
cambiar el modo que verá el Resumen. Lo que sí se comparte es `selectedDate` (y el ancla, que es global),
de modo que cambiar de periodo en una vista te deja en el mismo en la otra. Por eso `PeriodBar` acepta
`modes={false}`, que oculta el selector Mes/Año y mueve las flechas siempre de ciclo en ciclo.

## El rango siempre a la vista

La `PeriodBar` pinta el título (**«agosto 2026»**) y debajo el rango real (**«26 jul – 25 ago»**), que es
además el `<summary>` del control del ancla → [[ui-app]]. Se muestra **también con ancla 1**: es el único
sitio donde se descubre el ajuste, y sin él «agosto» significaría algo que no está escrito en ninguna
parte. Lo formatea `rangeLabel()`, que añade el año cuando el ciclo cruza diciembre.

## Porcentajes

En la vista Semanal, los `%` son **sobre los ingresos del periodo**, no sobre el gasto total. Si no hay
ingresos registrados valen `null` y se pintan como guion: **nunca dividir entre cero**. La misma regla
está en `summary().rate`, que devuelve 0 sin ingresos.

## Tendencia

`trendData()` produce 5 puntos (`S1`…`S5`) en modo ciclo y 12 (`ene`…`dic`) en modo año, siempre con
todos los puntos aunque estén a cero, para que el eje no salte entre periodos.

En modo año agrupa por **`cycleOf()`**, no por el mes natural de la fecha: con ancla 26 un gasto del 28
de diciembre pertenece al ciclo de enero, y agruparlo por `getMonth()` lo pintaría en «dic», al otro
extremo del eje.

Related: [[012-mes-financiero-anclado-al-cobro]] · [[calculations]] · [[preferencias]] · [[movimientos]] · [[charts]] · [[patrimonio]]
