# 4housing-eerr — Contexto del proyecto

App interna **Gestión · EERR** de 4housing (estado de resultados, presupuesto y
proyectos, con datos de Tango). Parte del portal unificado 4housing.

## Stack

- **Frontend:** un solo archivo `index.html` (HTML/CSS/JS vanilla). Trae embebida una
  librería (SheetJS/xlsx) para leer Excel — ojo al editar, es un bloque minificado grande.
  Acceso a datos por REST (`fetch` a `SB_REST` + helper `sbFetchAllPublic`).
- **Hosting:** GitHub Pages, org `4housing`, repo `4housing-eerr`.
  URL: https://4housing.github.io/4housing-eerr/ (el repo se transfirió desde
  `4housing-apps`; el `REDIRECT_URL` del login apunta a este dominio y debe estar en
  las Redirect URLs de Supabase Auth).
- **Backend:** Supabase **unificado** del portal → proyecto `wcpkpwxhqdcdljfwzcmy` (wcpk).
  Login **Microsoft (Azure)**. El ref/URL del proyecto es lo que usa la app.

## Datos y acceso (migración sept 2026 desde el proyecto viejo aaqp)

- La app guarda su estado en **`eerr_estado`** (clave/valor JSON) — es su tabla propia.
- Además **lee** 4 tablas de referencia de Compras: `compras_usd_diario`,
  `compras_usd_diario_oficial`, `compras_idx_facpce`, `compras_clasif_renglon`.
- **Acceso = dirección.** EERR lo ven quienes tienen `es_direccion=true` (hoy Pablo y
  Micaela), que ven todos los sectores. `eerr_estado` está gateada con
  `tiene_sector('eerr')`; no hay filas de sector `eerr` porque lo cubre dirección.
- Hay una compuerta al iniciar: si el usuario no puede leer `eerr_estado` (no tiene el
  sector), muestra pantalla "sin acceso".

## Reglas de trabajo — NO NEGOCIABLES

> **Criterio, no candado.** Estas reglas son el default. Se pueden saltar si el dueño
> de la decisión (Pablo) lo resuelve explícitamente — pero Claude debe **advertir ANTES**,
> con claridad, que la acción incumple tal regla y qué riesgo tiene, y esperar el OK.
> Claude nunca rompe una regla por su cuenta ni en silencio.

1. **No romper lo que ya funciona.** Preferí agregar antes que modificar. Si tocás
   código compartido, `grep` de todos los usos primero. Probá lo que tocaste, no solo
   lo que agregaste.
2. **SQL nunca se ejecuta solo.** Se entrega como `.sql` y lo corre una persona a mano
   en el SQL Editor de Supabase. Sin escritura directa a producción salvo autorización puntual.
3. **Orden de deploy:** primero el SQL (si agrega tablas/columnas), después el HTML.
4. **RLS siempre `authenticated`, nunca `anon`.** Toda tabla nueva con compuerta de sector.
5. **Secretos nunca en `index.html`** (es público). anon/publishable es pública por
   diseño; tokens y service keys, jamás.
6. **Validá el JS con `node --check`** antes de terminar (valida sintaxis, no
   comportamiento: si tocaste algo existente, verificá que siga andando).
7. **Cambios incrementales y aditivos:** una feature por PR, chico y reversible.
8. **Decisiones estructurales se cierran antes de codear.**
9. **Git:** `git pull` antes de empezar; ramas por feature + PR o coordinar antes de
   tocar el `index.html`; commits chicos, descriptivos, en español. Tras `stash pop`/merge,
   chequeá que no queden marcadores de conflicto (`<<<<<<<`) antes de commitear.
10. **Nombres de tablas por sector:** `eerr_` acá (`eerr_estado`); el resto
    `fhcomercial_`, `labocomercial_`, `diseno_`, `planificacion_`, `compras_`, `logistica_`.
    `core_` reservado.
11. **Datos de negocio nunca al repo público** (dumps `.sql` gitignoreados).
12. **Diagnosticar con evidencia** (`grep`/`diff`), no adivinar. Reportar resultados
    con fidelidad: si algo falla o se saltó, decirlo con la salida real.

## Cómo entregar

- HTML/JS: archivo completo actualizado, validado con `node --check`.
- SQL: archivo `.sql` separado; nunca ejecutado contra producción sin que lo revise y
  corra una persona.

## Estándar de tablas — OBLIGATORIO (pedido de Micaela, 2026-12)

Toda tabla nueva (de esta app o de cualquier otra cosa que se pida) tiene SIEMPRE, sin que haya que pedirlo:

1. **Encabezado inmovilizado** al bajar (la tabla va dentro de `.table-wrap.eerr-wrap`, que acota el alto, con `table.grid`
   y las columnas de etiqueta como `.fz`).
2. **Columnas redimensionables** arrastrando el borde del encabezado (`colResizeInit`; el ancho queda en el navegador).
3. Botón **"Ajustar columnas"** (ancho según el contenido, `autoFitTable`) y botón **"Restaurar columnas"** (vuelve al ancho
   original, `tpRestaurar`).
4. **Filtro tipo Excel con buscador** (caret `▾` en el encabezado, `tpTh` / `tpAbrirFiltro`) y botón "Quitar filtro". El popup
   tiene el mismo aspecto que en la app de Compras: tarjeta redondeada, buscador, "(Seleccionar todo)", **Aplicar** verde y **Limpiar**
   blanco con borde (se estila por CSS en `#ptoFilterPop`, todos los filtros de columna lo comparten).
5. Las etiquetas de la primera columna van en una sola línea siempre que se pueda (letra chica antes que dos líneas).

**Elegir un valor de una lista cerrada dentro de una tabla** (ej. el concepto de cada fila del detalle de Inversiones): no usar el
desplegable nativo (`<select>` / `<datalist>`: letra grande y sin estilo). Usar una lista propia que sugiere mientras se escribe
(`invSugActualizar`: tarjeta blanca, letra chica, flechas + Enter, clic o Esc), con el mismo estilo que el filtro.

Receta: HTML con barra de botones + `<div class="table-wrap eerr-wrap"><table id="X"></table></div>`; al final del render, registrar
`TP_FUENTE.X={rerender:renderX}` y llamar `tpMejorar("X")` (ver la solapa Inversiones). Si una tabla ya tiene filtros propios por columna
(ej. el detalle de Inversiones), se mantienen y se le suman las demás cosas.
