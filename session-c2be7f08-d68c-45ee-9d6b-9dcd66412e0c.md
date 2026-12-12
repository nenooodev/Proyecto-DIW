# Unificar iconos Figma y proyecto

**Session ID:** ses_d95115e2effe6OIS5XY1NGuO28
**Created:** 12/12/2026, 4:45:53 PM
**Updated:** 12/12/2026, 6:57:11 PM

---

## User

modifica el figma para que los iconos usados en mi proyecto coincidan con el figma, con los mismos nombres

---

## Assistant

Voy a revisar los iconos de tu proyecto y localizar tu archivo de Figma para alinear nombres y componentes.

---

## Assistant

En el código hay 20 iconos Material Symbols distintos. Ahora voy a inspeccionar el Figma para ver cómo se llaman allí y qué falta.

---

## Assistant

Voy a crear la sesión de Figma e inspeccionar páginas y componentes de iconos existentes antes de cambiar nada.

---

## Assistant

En la sección Icons de Components hay 21 símbolos con nombres como `Profile`, `Compass`, `Back Arrow`… que no coinciden con los 20 nombres del código. Voy a inspeccionar sus capas internas y dónde se usan antes de renombrar.

---

## Assistant

Hay 91 instancias en Components y 115 en Mockups de esos iconos. Antes de mapear, voy a comprobar en el código qué glifos reales hay detrás de `accessible`, `check_box`, `settings`, GPS, etc.

---

## Assistant

Confirmados: `Compass→explore`, `View→visibility`, `Accesible→check_box`, `Wheelchair→accessible`. Faltan en Icons `settings` y `add`, y `GPS Arrow` apunta hacia abajo frente a `navigation`. Voy a inspeccionar File Input, Side Option Panel e Input para ver dónde están esos huecos.

---

## Assistant

Aparecen mains huérfanos fuera de Icons: dos `Settings`, `Misc/ant-design:star-filled` y `basil:caret-down-solid`. Voy a localizar dónde se usan esos dos últimos y revisar el chevron del select en código.

---

## Assistant

Antes de decidir el alcance, voy a probar si renombrar un componente principal (`Search→search`) actualiza también los nombres de sus instancias en Components y Mockups.

---

## Assistant

La prueba funciona: al renombrar el main, todas las instancias en Components y Mockups pasan a llamarse `search` automáticamente. Voy a comparar los dos engranajes `Settings` huérfanos antes de consolidarlos.

---

## Assistant

`GPS Arrow` tiene el vector rotado -130° y descentrado; para que coincida con `navigation` (punta al NE) lo reconstruiré con el SVG oficial de Material Symbols. Voy a obtenerlo.

---

## Assistant

Ya tengo el mapa completo código↔Figma. Antes de aplicar cambios masivos necesito que confirmes tres decisiones de alcance:

---

## User

para los iconos de accesibilidad buscame equivalentes en material, son una silla de ruedas y un hombre con andador

---

## Assistant

Confirmo las opciones recomendadas y busco en Material Symbols el equivalente del hombre con andador; la silla ya la tengo (`accessible`, la que usa tu código).

---

## Assistant

Equivalentes confirmados con los SVG oficiales:
- **Silla de ruedas → `accessible`** (es el que ya usa tu código en `componentes.html:1035`)
- **Hombre con andador → `elderly`** (persona mayor apoyada en un bastón; Material no tiene un icono de andador con ruedas, es lo más parecido)

Aplico el plan aprobado: renombrar en Icons, reconstruir `navigation`, crear `add`, consolidar `settings` y sustituir la star de Review. Empiezo con los renombres y `navigation`.

---

## Assistant

Renombres y `navigation` aplicados sin errores; `settings` ya está dentro de la sección Icons. Ahora: swaps de Settings/Star en las definiciones, creación de `add` y reemplazo del plus en File Input.

---

## Assistant

Swaps y `add` aplicados sin errores y tamaños conservados. Ahora verifico: lista de Icons, instancias restantes con nombres antiguos en Components/Mockups y capturas de las piezas tocadas.

---

## Assistant

Detectado un problema: el `settings` de Menu Option se renderiza como un cuadrado azul en vez de engranaje tras el swap. Voy a inspeccionar fills/strokes del main y de las instancias para corregirlo.

---

## Assistant

Causa: al intercambiar el main, la instancia heredó el relleno azul también en el segundo vector del nuevo `settings` (un cuadrado 24×24 que en el main no tiene relleno). Lo corrijo vaciando ese relleno en las 8 instancias de definición.

---

## Assistant

Engranaje corregido en Menu Option y Side Option Panel. Verificación final del inventario de la sección Icons:

---

## Assistant

Hecho en tu Figma ([Components → Icons](https://www.figma.com/design/ipV0P6FMdSz1lAe6mR5cnu/Proyecto-DIW?node-id=586-92)). Los 20 iconos del código existen ahora como componentes en la sección **Icons** con el nombre exacto del ligature Material:

| Antes en Figma | Ahora |
|---|---|
| Restaurant / Profile / Search / Bookmark / Edit | `restaurant` / `account_circle` / `search` / `bookmark` / `edit` |
| Back Arrow / Up Arrow / Cross | `arrow_back` / `arrow_upward` / `close` |
| Compass / View | `explore` / `visibility` |
| GPS Pin / GPS Marker / GPS Arrow | `location_on` / `my_location` / `navigation` |
| Star Icon / Camera / Log Out | `star` / `photo_camera` / `logout` |
| Wheelchair / Accesible | `accessible` / `check_box` |
| — (no existía) / Settings huérfano | `add` (nuevo) / `settings` (movido a Icons) |

**Iconos de accesibilidad (tu pregunta):**
- Silla de ruedas → **`accessible`** (el que ya usa tu código en `componentes.html:1035`).
- Hombre con andador → **`elderly`**: persona mayor encorvada apoyada en un bastón, en la misma postura/lado que tu dibujo. Ojo: Material no tiene un icono de andador con ruedas; `elderly` es un bastón. Si algún día lo usas en código, el ligature es `elderly`. He renombrado tu `Walker` a `elderly` en Figma (en Mockups ya se usa en los Accesibility check de Place/Route Info).

**Cambios extra aplicados:**
- `navigation`: el glifo apuntaba hacia abajo; lo he reconstruido con el SVG oficial de Material Symbols Rounded (apunta arriba, como en `start-route.html`). Verificado en Route Selection Panel.
- `add`: creado el componente desde el plus de File Input y sustituido el vector suelto por una instancia `add` en File Input (wireframe y alta fidelidad), conservando tamaño y color.
- `settings`: las instancias de Menu Option apuntaban a un Settings antiguo huérfano; ahora usan el canónico, y el engranaje se renderiza bien (corregido un relleno heredado que lo tapaba con un cuadrado).
- Review: su estrella `Misc/ant-design:star-filled` sustituida por el `star` canónico.
- Renombrar cada main ha actualizado automáticamente todas sus instancias: **0 nombres antiguos** quedan como iconos en Components y Mockups.

Se mantienen, tal como elegiste, los dibujos actuales (salvo `navigation`) y sin tocar: `Partially accesible`, `Not Accesible` y el `basil:caret-down-solid` de los selects. Quedan además dos componentes huérfanos sin uso e invisibles (el antiguo `Settings` 18px y la star de ant-design), ya sin instancias; si quieres, los elimino en otra pasada.

---

## User

meteme en el proyecto los accesibility checks de figma, buscando iconos similares en la biblioteca de material

---

## Assistant

Voy a revisar cómo están los Accesibility check en los mockups de Figma y dónde encajan en tus páginas actuales, buscando los equivalentes Material para cada nivel.

---

## Assistant

En los mockups solo aparecen dos combinaciones (`accessible+check_box` y `elderly+check_box`), pero tu sección Icons también tiene los niveles parcial/no accesible. Voy a verificar sus equivalentes Material antes de maquetar.

---

## Assistant

Equivalentes perfectos para los niveles: `warning` (triángulo con `!`, con FILL 1 queda sólido como el de Figma) y **`disabled_by_default`** (cuadrado con X; con FILL 1, cuadrado sólido con X, igual que tu `Not Accesible` — `cancel` es círculo, peor). Reviso el sistema de spacing y el catálogo antes de maquetar.

---

## Assistant

El CSS compilado es la salida `compressed` de `npm run build`, y hay cambios sin commitear previos que no voy a tocar. Aplico: fila `.accessibility-checks` en SCSS, los dos checks en `place-info.html` y `route-info.html` (tras la foto, como en Figma) y el catálogo en `componentes.html`.

---

## Assistant

Compila y la clase queda en el CSS (gap 2rem = 32px, como en Figma). Verifico el render real con Firefox headless:

---

## Assistant

En `route-info` también se ven. La captura del catálogo no saltó al ancla; fuerzo ventana alta y recorto la sección para comprobar `warning` y `disabled_by_default`:

---

## Assistant

Las cuatro combinaciones del catálogo renderizan correctamente. Confirmo líneas exactas para citarlas:

---

## Assistant

Hecho. Los Accesibility checks de Figma ya están en el proyecto, con sus equivalentes de Material Symbols Rounded verificados en la biblioteca oficial:

| Figma | Material | Por qué |
|---|---|---|
| Wheelchair | `accessible` | Símbolo internacional de acceso; ya lo usabas |
| Walker (hombre con andador) | `elderly` | Persona mayor con bastón; Material no tiene andador con ruedas |
| Accesible (cuadrado ✓) | `check_box` | Con tu `FILL 1` queda cuadrado sólido con ✓, como el de Figma |
| Partially accesible (triángulo !) | `warning` | Con `FILL 1`, triángulo sólido con `!` |
| Not Accesible (cuadrado X) | `disabled_by_default` | Cuadrado con X (no `cancel`, que es círculo) |

**Cambios:**
- `place-info.html:56` y `route-info.html:56`: nueva fila `.accessibility-checks` tras la foto y antes del formulario de reseña (mismo orden que el Content de los mockups), con las dos combinaciones de Figma: `accessible + check_box` y `elderly + check_box`, cada una con su `aria-label` («Wheelchair; accessible» / «Walker; accessible»).
- `scss/components/_accessibility-check.scss:3`: clase `.accessibility-checks` (flex, gap `2rem` = 32px, igual que el frame `Accesibility checks` de Figma). CSS recompilado con `npm run build`.
- `componentes.html:1044`: el catálogo pasa de 1 demo a 4 — las dos de los mockups más `accessible + warning` y `accessible + disabled_by_default`, documentadas como equivalentes de los iconos *Partially/Not Accesible* de la sección Icons (esos no aparecen en los mockups).

**Verificación:** capturas headless en Firefox a 412px de `place-info.html` y `route-info.html` (los checks se ven bajo la foto, antes de los selects) y del catálogo completo (los 4 ligatures renderizan: silla, persona con bastón, ✓, triángulo y X). No he tocado tus cambios previos sin commitear (`_review.scss`, `_star-bar.scss`, `_custom-properties.scss`).
