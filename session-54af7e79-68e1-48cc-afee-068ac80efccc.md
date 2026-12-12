# Iconos Material en mockups Figma

**Session ID:** ses_d94475ebbffe2XNbWBgHm3VGL6
**Created:** 12/12/2026, 8:26:31 PM
**Updated:** 12/12/2026, 9:17:38 PM

---

## User

modificame el figma pagina mockups para que los iconos se correspondan con los aqui usados (Material) https://www.figma.com/design/ipV0P6FMdSz1lAe6mR5cnu/Proyecto-DIW?node-id=975-1532&p=f&t=m5SqrwQMV70N01fr-0

---

## Assistant

Voy a localizar en el proyecto los iconos Material usados y actualizar la página Mockups de Figma para que coincidan.

---

## Assistant

En el código se usan 23 iconos `Material Symbols Rounded`: `search, bookmark, settings, account_circle, arrow_back, star, restaurant, accessible, elderly, check_box, warning, disabled_by_default, navigation, location_on, my_location, visibility, explore, close, arrow_upward, add, edit, photo_camera, logout`. Ahora inspecciono la página Mockups en Figma.

---

## Assistant

Sesión creada. Inspecciono la estructura de Mockups antes de tocar nada.

---

## Assistant

Los Mockups ya usan componentes locales llamados como Material (`search`, `star`, `accessible`…), pero faltan `warning`, `disabled_by_default` y `add`, y hay un `basil:caret-down-solid` ajeno. Reviso visualmente si los glifos locales son realmente Material Rounded y qué ofrece el kit Material 3.

---

## Assistant

Clave: en código todos los iconos son `Material Symbols Rounded` con `FILL 1` (`scss/components/_icon.scss:10`). En Figma varios son contorno. Verifico los glifos locales y los huecos (`warning`, `disabled_by_default`, `add`, caret de los selects).

---

## Assistant

El set local `Icons` (página Components) tiene exactamente los 23 iconos, pero mezclados: contorno (`search`, `arrow_back`, `arrow_upward`, `close`, `elderly`, `logout`, `navigation`, `visibility`, `restaurant`, `add`…) frente a rellenos correctos, y dos mal nombrados (`Partially accesible` = `warning`, `Not Accesible` = `disabled_by_default`). Voy a sustituir los glifos por los SVG oficiales `Material Symbols Rounded` `FILL=1, wght=400, opsz=24`, conservando nombres/tamaños de componente. Primero consigo los SVG.

---

## Assistant

La fuente exacta `FILL=1, wght=400, opsz=24` trae los glifos con el nombre del icono. Antes de sustituir, reviso cómo se colorean los vectores actuales para no romper los overrides de color de los componentes consumidores (`Star`, `Button`, etc.).

---

## Assistant

`location_on` no está como glifo con ese nombre en la fuente actual (renombrado). Reviso el mapeo de ligaduras para obtener el glifo correcto de cada nombre usado en el HTML.

---

## Assistant

Resuelto: `location_on` en la fuente actual es el glifo `place`. Ahora inspecciono fills/overrides de los masters actuales.

---

## Assistant

Los vectores hijos reportan coordenadas en el espacio del master, así que ajustaré cada glifo al bbox del icono original. Genero los paths transformados y hago un piloto con 5 iconos representativos antes del lote completo.

---

## Assistant

Ojo: las coordenadas de la fuente están en Y hacia arriba, así que el transform debe voltear la Y (si no, `search` saldría con el mango arriba). Piloto con `star`, `search`, `elderly`, `arrow_upward` y `logout`.

---

## Assistant

La API espera `data`, no `pathData`. Reintento el piloto de `star`.

---

## Assistant

El piloto confirma que los colores/overrides se conservan, pero la estrella sale aplastada verticalmente. Diagnostico la geometría: reviso el path asignado y el `vectorNetwork` resultante.

---

## Assistant

Encontrado el bug: mi generador concatenaba los pares de coordenadas sin espacio (`22.5005.508`), y el parser de Figma lo lee como `22.5005 .508` — por eso se aplasta en Y. Lo corrijo y reasigno `star`.

---

## Assistant

Piloto validado: estrella Material perfecta y colores conservados. Aplico los otros 4 del piloto (`search`, `elderly`, `arrow_upward`, `logout`) y compruebo.

---

## Assistant

El parser legacy de Figma no admite `H/V`. Convierto todas las rutas a solo `M/L/Q/C/Z` y regenero.

---

## Assistant

La captura de la sección parece cacheada (los 4 iconos se ven igual). Verifico en un frame de Mockups, donde el piloto de `star` sí se reflejó al instante.

---

## Assistant

En Mockups sí se ve: `search` con anillo grueso y `elderly` relleno sólido, colores intactos. Aplico el resto (18 iconos) por lotes, con checksum de cada path para detectar errores de transcripción.

---

## Assistant

Lote A correcto (checksums exactos). Lote B: `edit`, `bookmark`, `restaurant`.

---

## Assistant

Lote C correcto, incluidos los renombres a `warning` y `disabled_by_default`. Lote D: `location_on` y `accessible`.

---

## Assistant

`account_circle` correcto (checksum con diferencia de redondeo de 0.01). Ahora `settings`, el path más largo, en dos mitades.

---

## Assistant

`settings` correcto. Quedan 4: `my_location`, `photo_camera`, `explore`, `visibility`.

---

## Assistant

Los 23 iconos del código ya están sustituidos. Queda el caret `basil:caret-down-solid` de los selects de Mockups. Reviso si ese componente es local editable o de librería.

---

## Assistant

El caret también era editable: ahora es `expand_more` Material en el mismo hueco. Verificación final: auditoría de iconos por frame y capturas de todas las pantallas Mockups.

---

## Assistant

Las descargas con urllib quedaron vacías; repito con `curl`.

---

## Assistant

Todas las pantallas verificadas visualmente sin glifos rotos. Guardo una versión del archivo con el cambio.

---

## Assistant

Hecho. La página **Mockups** de [Proyecto-DIW](https://www.figma.com/design/ipV0P6FMdSz1lAe6mR5cnu/Proyecto-DIW?node-id=975-1532&p=f) ya usa los mismos iconos que el código: **Material Symbols Rounded, `FILL 1`, `wght 400`, `opsz 24`** (como en `scss/components/_icon.scss:10`).

**Qué estaba mal y qué he cambiado**
- Estilo: varios iconos eran de contorno fino (`search`, `arrow_back`, `arrow_upward`, `close`, `elderly`, `logout`, `navigation`, `visibility`, `restaurant`, `add`) o de otra familia, frente al relleno del código. He sustituido el glifo de los **23 iconos usados en el HTML** (`accessible, account_circle, add, arrow_back, arrow_upward, bookmark, check_box, close, disabled_by_default, edit, elderly, explore, location_on, logout, my_location, navigation, photo_camera, restaurant, search, settings, star, visibility, warning`) por el path oficial de la fuente exacta que carga la web.
- Nombres: `Partially accesible` → `warning` y `Not Accesible` → `disabled_by_default`.
- El caret `basil:caret-down-solid` de los selects → `expand_more` Material.

**Cómo está hecho**
- Solo he reemplazado el path del vector dentro de cada componente de icono existente, conservando su id, su fill (misma variable de color), sus overrides en los componentes consumidores (`Star`, `Button`, `SearchBar`…) y los tamaños de instancia en Mockups (28/24/32/46/72 px, igual que las variables del SCSS). Sin cambios de layout, textos ni colores.
- Aviso de alcance: los componentes de icono son compartidos (viven en la sección `Icons` de la página Components) y muchos están anidados dentro de otros componentes (p. ej. `star` dentro de `Star`, `account_circle` dentro de `Review`), así que no se podían corregir solo desde Mockups. Al corregir el master, se actualizan Mockups y también el resto de páginas que usen esos iconos, visualmente y sin tocar su estructura.

**Verificación**
- Checksum numérico de cada path aplicado = path esperado (23/23).
- Auditoría por frame de Mockups contrastada con cada HTML (`index`, `search`, `account`, `place-preview`, `place-info`, `route-info`, `start-route`, `in-route`…): iconos y posiciones coinciden.
- Capturas de las 15 pantallas (móvil + desktop) revisadas una a una: ningún glifo roto ni deformado, colores de estado intactos (estrellas moradas/grises, checks azules…).
- Versión guardada en el historial: `2432176522153663933` («Mockups: iconos Material Symbols Rounded FILL=1»).

Dos notas preexistentes que he dejado tal cual por estar fuera del alcance de iconos: el `photo_camera` de Place/Route Info es el placeholder de la foto (en código es un `<img>`), y el Place Preview de escritorio en Figma tiene 2 botones frente a los 3 del HTML responsive.
