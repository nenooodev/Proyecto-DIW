# Órbita 3: maquetación del sistema de diseño

## Enlaces

| Qué | Enlace |
|---|---|
| Proyecto publicado (GitHub Pages) | https://nenooodev.github.io/Proyecto-DIW/ |
| Catálogo de componentes | https://nenooodev.github.io/Proyecto-DIW/componentes.html |
| Archivo de Figma | https://www.figma.com/design/ipV0P6FMdSz1lAe6mR5cnu/Proyecto-DIW |
| Brief del proyecto | [BRIEF.md](BRIEF.md) |
| Órbita 2 (sistema visual) | [ORBITA2.md](ORBITA2.md) |
| Registro de uso de IA | [CHANGELOG.md](CHANGELOG.md) y carpeta `chats/` |

## Dónde está cada cosa

| Entregable | Dónde |
|---|---|
| Pantallas | `index.html`, `search.html`, `place-preview.html`, `place-info.html`, `route-info.html`, `start-route.html`, `in-route.html`, `account.html` |
| Catálogo de componentes con variantes y estados | `componentes.html` |
| Tokens (primitivos y semánticos) | `scss/settings/_tokens.scss` y `scss/settings/_custom-properties.scss` |
| Componentes (un parcial por componente) | `scss/components/` |
| CSS compilado que cargan las páginas | `css/main.css` |

## Cómo se ha trasladado Figma a código

Las pantallas salen de los frames de Figma y los componentes recrean las
variantes y estados definidos allí, con los mismos nombres. La escala de
espaciado es la de Figma (base 4) y los paddings y gaps de cada componente se
han igualado a los de su frame. El código es fluido (100 %) mientras que el
frame de Figma es fijo a 412 px con el contenido a 16 px de los bordes, así
que en pantallas más anchas la composición se abre sin cambiar los valores.

Diferencias conocidas con Figma:

- El estado de foco de teclado (`:focus-visible`) no existe como variante en
  Figma; se ha añadido en código usando los tokens del sistema, porque la
  rúbrica lo exige.
- El buscador es una representación visual sin input, así que se mantiene
  como contenedor y no como `form`/`search`, que sería semánticamente falso.
- En `componentes.html` el título del modal es `h3` y no `h1` como marca la
  guía de estilos, para no romper la jerarquía de encabezados del catálogo.

## Decisiones por criterio

### RA1-a · Comunicación visual
Jerarquía y composición de los frames trasladadas tal cual; la estructura se
mantiene con la letra al 200 % (commit de arreglos para 200 %).

### RA1-b · Color y tipografía
Paleta análoga de azules de la Órbita 2 (primario `#613DFF`, secundario
`#13759F`), con Merriweather Sans y Ek Mukta. Títulos con `clamp()` para
tipografía fluida (`scss/elements/_text.scss`). Iconos con la librería
Material Symbols, sin SVG sueltos.

### RA1-f · Plantillas y componentes
`componentes.html` muestra todos los componentes del sistema con sus
variantes y estados en modo claro y oscuro, de forma que se puede montar una
pantalla nueva reutilizando clases sin escribir CSS nuevo.

### RA2-a · HTML semántico
Un `h1` por página y jerarquía de encabezados sin saltos; `main`, `header`,
`nav`, `footer`, `section` y `article` donde corresponden, y `div`/`span`
solo como contenedores e iconos decorativos (`aria-hidden`). Las 9 páginas
validan en el W3C con 0 errores; quedan avisos informativos de barras
finales en etiquetas vacías.

### RA2-c · Estilos globales e ITCSS
Arquitectura ITCSS con `@layer` (settings, tools, generic, elements, objects,
components, utilities) en `scss/main.scss`. Tokens primitivos y semánticos
con los nombres de las variables de Figma, modo oscuro con `light-dark()`,
cero `!important` y cero estilos en línea.

### RA2-d · Modo oscuro y movimiento
El modo oscuro sigue el ajuste del sistema (`light-dark()`), es intencional
que no haya selector propio ni persistencia. `prefers-reduced-motion`
respetado en `scss/utilities/`.

### RA2-e · Estados
Cada componente recrea las variantes y estados de Figma (hover, desactivado y
error, incluido el Error Form) más el foco de teclado con `:focus-visible`,
con los valores de cada estado saliendo de tokens de componente.

### RA2-f · Adaptable
Flexbox y Grid sin alturas fijas; breakpoint en rem a 1000 px
(`$width-laptop`, `scss/utilities/_responsive.scss`) y una container query
para el contenido de información (`scss/objects/info-minipanel.scss`,
compacto por debajo de 400 px). Sin anchos ni altos fijos en px en el botón.

### RA2-g · BEM
Bloque, elemento y modificador coherentes, un parcial Sass por componente en
`scss/components/`, selectores de una sola clase y nombres de componente,
parte y variante iguales a los de Figma.

## Uso de IA

Las pantallas salen de mi Figma (la principal la hice yo) y el resto de la
maquetación ha sido desarrollo con IA a partir de ese diseño, revisado y
corregido por mí contra la rúbrica. El detalle está en el
[CHANGELOG.md](CHANGELOG.md) y las conversaciones guardadas en `chats/`.

## Lo que ha quedado pendiente

<!-- Revisar antes de entregar: deja aquí solo lo que siga sin estar. -->
Nada de lo evaluable: código, catálogo de componentes y esta guía están
completos. Quedan avisos informativos del validador W3C (barras finales en
etiquetas vacías), sin errores.

## Cambios en el diseño

He hecho cambios en el diseño, también reflejados en figma: He cambiado los iconos a una única librería (siendo la elegida Material) ya que con varias librerías distintas, aunque en el diseño no se notara era muy caótico a la hora de maquetar en un entorno real.
He modificado el componente review y el subtítulo del header de place-info.html para que muestre las estrellas como la típica barrita, y no como un número y una estrella, de esta manera me parece mucho más sencillo leer la valoración de un sitio sobre todo teniendo en cuenta que una parte de mi público es la tercera edad, a los que un número pequeño pegado a una estrella podría hacérsele difícil de leer.
También he aplicado el feedback de la órbita 2 ahora todos los elementos de las pantallas están en inglés, y sin faltas de ortografía. Lo único que no he cambiado respecto al feedback de la órbita anterior es la subida de contraste de los colores que están a 4,9, ya que la app tiene una estética muy marcada y se me ha complicado encontrar parejas con mejor contraste sin perder identidad
