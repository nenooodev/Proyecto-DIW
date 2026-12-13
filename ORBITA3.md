# Órbita 3: maquetación del sistema de diseño

## Enlaces

| Qué                               | Enlace                                                           |
| --------------------------------- | ---------------------------------------------------------------- |
| Proyecto publicado (GitHub Pages) | https://nenooodev.github.io/Proyecto-DIW/                        |
| Catálogo de componentes           | https://nenooodev.github.io/Proyecto-DIW/componentes.html        |
| Archivo de Figma                  | https://www.figma.com/design/ipV0P6FMdSz1lAe6mR5cnu/Proyecto-DIW |
| Brief del proyecto                | [BRIEF.md](BRIEF.md)                                             |
| Órbita 2 (sistema visual)         | [ORBITA2.md](ORBITA2.md)                                         |
| Registro de uso de IA             | [CHANGELOG.md](CHANGELOG.md) y carpeta chats/                    |
| css                               |

## Decisiones

Sass. Aparte de los parciales tengo una función rem que usa sass:math para convertir px a rem y de ahí salen todas las variables de espaciado tipografía radios y sombras, también tengo los tokens como mapas de Sass que recorro para generar las custom properties de :root y resolver el modo claro y oscuro con light-dark() porque ya es CSS nativo, cuatro mixins en que son elevation-1 y elevation-0 para las sombras, container para el borde y focus-ring para el anillo de foco y se repiten en botones inputs selects buscador opciones de menú estrellas y reseñas, el anidamiento con & para el BEM y las media queries dentro de cada componente, y todo lo cargo en scss/main.scss con meta.load-css dentro de @layer settings, tools, generic, elements, objects, components y utilities, no he necesitado @extend ni placeholders ni @if/@for porque las variantes las resuelvo con las custom properties de cada componente como el --button-bg en .button

## Cómo se ha trasladado Figma a código

Las pantallas salen de los frames de Figma y los componentes recrean las
variantes y estados definidos allí, con los mismos nombres. La escala de
espaciado es la de Figma (base 4) y los paddings y gaps de cada componente se
han igualado a los de su frame.

He hecho cambios en el diseño, también reflejados en figma: He cambiado los iconos a una única librería (siendo la elegida Material) ya que con varias librerías distintas, aunque en el diseño no se notara era muy caótico a la hora de maquetar en un entorno real.
He modificado el componente review y el subtítulo del header de place-info.html para que muestre las estrellas como la típica barrita, y no como un número y una estrella, de esta manera me parece mucho más sencillo leer la valoración de un sitio sobre todo teniendo en cuenta que una parte de mi público es la tercera edad, a los que un número pequeño pegado a una estrella podría hacérsele difícil de leer.
También he aplicado el feedback de la órbita 2 ahora todos los elementos de las pantallas están en inglés, y sin faltas de ortografía. Lo único que no he cambiado respecto al feedback de la órbita anterior es la subida de contraste de los colores que están a 4,9, ya que la app tiene una estética muy marcada y se me ha complicado encontrar parejas con mejor contraste sin perder identidad
Tambien he cambiado los indicadores de cuando estás en una ruta y el contenedor con los campos de la pagina para empezar ruta, ahora están más abajo, para que en los iPhone no sean tapados por la dynamic island

Por comentar otra cosa que es distinta al prototipo de figma, las option de los select ya que el navegador no me deja aplicar todos los estilos del componente option a dichas etiquetas, con lo cual es un componente que solo podria recrear mediante js

Componentes. Tengo los del catálogo con un parcial por componente en scss/components, el Button con las variantes Default Light Light reversed y Deactivated y los estados hover y focus-visible también como enlace con icono, el Circle Button con su hover, el Menu Option horizontal y vertical con hover y la versión static para las opciones que todavía no funcionan, la SearchBar como enlace estática big y expanded, el Input pill con padding y area y su anillo de foco, el Select cerrado en cada uno de sus valores con la Option desplegable, el Tag de accesibilidad y el de método de movimiento, la StarBar editable en el formulario de reseñas y estática con role img en las reseñas y subtítulos, la Review publicada y el Review Form en vacío lleno y con error, el Info Card Header con categoría y valoración y su variante solo categoría, el Route Indicator y el Route Status de la ruta en curso, el File Input para seleccionar un documento, el Accessibility Check combinando el método con el nivel, el Session Modal con Login Sign Up y Choose Method aunque todavía sin flujo de sesión real, los iconos de Material Symbols Rounded con un tamaño por contexto, y las composiciones que salen de piezas que ya tenía como el Route Selection Panel, el Side Option Panel de la navegación de escritorio y el pie de formulario con los botones de acciones

Diseño adaptable. Solo tengo un breakpoint a 1000px, que seria donde empieza aproximadamente la resolucion de portatil, esto es porque mis pantallas de movil se ensanchan bien por tanto no vi la necesidad de meter un breakpoint para tablet, y en cuanto a PCs pues al consistir el layout de escritorio de simplemente una sidebar con el mismo contenido de las paginas de móvil, no vi la necesidad de meter más, al final mi aplicación al ser de mapas y por tanto requerir de una portabilidad creo que debo centrarme sobre todo en la experiencia mobile first
Tengo una container query donde el Info Container se declara contenedor con container: info-content / inline-size y el Info Minipanel de los selects de accesibilidad y método de movimiento del formulario de reseñas responde a eso con @container info-content cuando el panel es estrecho los dos selects se apilan a ancho completo en vez de ir en fila como píldoras y como depende del ancho del panel y no del viewport se adapta igual en un móvil pequeño en la sidebar de escritorio y con el zoom del navegador muy alto, que con un media query de pantalla no se distinguiría

Modo oscuro. No he hecho cambios en los colores respecto al modo oscuro de la orbita2

## Uso de IA

He usado la ia para pequeñas refactorizaciones y correciones a lo largo de la órbita, creo que lo más gordo que l he pedido ha sido ayuda con la maquetación de las páginas de información inicial porque era mucho contenido.

## Lo que ha quedado pendiente

Como menciono más arriba, buscar unos colores con más contraste de 4,9 como indicaba el feedback de la orbita 2, cosa que no he encontrado porque ninguna de las paletas con más contraste me parecía mantener la estética de la app. En cuanto a lo evaluable no falta nada
