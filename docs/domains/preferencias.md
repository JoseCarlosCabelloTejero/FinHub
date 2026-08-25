---
tags: [type/domain, domain/periodos, area/cliente]
up: "[[00-index]]"
---

# Dominio: preferencias

Lo único del modelo que **no viaja al servidor**.

**Fuente de verdad**: `src/types.ts` · `savePreferences`/`loadPreferences` en [[db]]

```ts
interface Preferences { periodMode: 'month' | 'year'; selectedDate: string; cycleStartDay: number }
```

Store `preferences` de IndexedDB, **clave `'main'`** (out-of-line: un único registro, como `meta`).

`cycleStartDay` (1..28) es el día en que empieza tu mes financiero: el día que cobras. **1 = mes
natural**, y es el default de quien no lo toque → [[periodos]] · [[012-mes-financiero-anclado-al-cobro]]

## Los campos nuevos se completan al leer

Añadir un campo **no obliga a subir la versión de IndexedDB** (el store es un único registro out-of-line
y IDB no valida forma), pero sí obliga a mezclarlo con un default:

```ts
export async function loadPreferences() { const saved = await (await dbPromise).get('preferences', 'main'); return saved && { ...DEFAULT_PREFERENCES, ...saved }; }
```

Es el mismo truco que `getSyncMeta()` y no lo era hasta la ADR 012: `loadPreferences()` devolvía el
registro crudo, y como `App.tsx` hace `setPrefs(saved)` **tal cual**, un registro guardado antes de que
existiera `cycleStartDay` habría metido `undefined` en el estado y los cálculos del ciclo habrían dado
`NaN`. Cualquier campo que se añada en el futuro tiene que entrar en `DEFAULT_PREFERENCES`.

## Se guardan solas

```ts
useEffect(() => { if (!loading) savePreferences(prefs) }, [prefs, loading]);
```

El guard `if (!loading)` **evita sobrescribir lo que se acaba de cargar en el arranque**: sin él, el
primer render con los valores por defecto (`month` + hoy) pisaría lo guardado antes de que
`loadPreferences()` resolviera.

No hay `await` ni `reload()` detrás: no son datos derivados, así que el ciclo de "escribir y recargar"
de [[ui-app]] no aplica aquí.

## Por qué NO se sincronizan

Son **estado de navegación**, no datos del usuario: en qué periodo estabas mirando, si veías por ciclo o
por año, y dónde pusiste el ancla. Sincronizarlas tendría dos costes y ningún beneficio:

- Cada vez que cambias de mes en el portátil, el móvil daría un salto de vista al sincronizar.
- Añadiría una cuarta tabla, su RLS, su LWW y su lugar en el outbox para un dato que se regenera solo.

Consecuencia asumida: al entrar en un dispositivo nuevo empiezas en el **ciclo actual**, no donde lo
dejaste en el otro — y con el **ancla en 1**, así que hay que volver a ponerla. Se asume: es un ajuste de
una vez, y sincronizarlo no compensa la tabla que costaría.

## Qué sí hay en el servidor

Solo `sync_meta`, con el `wipe_epoch`, y **no es una preferencia**: es bookkeeping de sincronización.
→ [[borrado-total]] · [[postgres-schema]]

El bookkeeping local equivalente vive en el store `meta` (`SyncMeta`) → [[indexeddb-stores]]. Ojo con
la diferencia: `clearAllData()` **sí** vacía `preferences`, porque "Borrar todo" restablece también la
vista.

Related: [[periodos]] · [[db]] · [[ui-app]] · [[012-mes-financiero-anclado-al-cobro]]
