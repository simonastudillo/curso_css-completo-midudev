# Propiedades y valores

## Color

Color de texto, puede recibir valores en formato hexadecimal, RGB, HSL o nombres de colores.

```css
color: rgba(0, 0, 255, .1); /*  LEGACY */
color: rgb(0 0 255 / 0.1); /* Moderno */
color: hsl(348, 83%, 44%); /* Más moderno */
color: oklch(348 83 44 / 50%); /* Futuro */
color: transparent; /* Texto transparente */
color: #09f;
```

## Background

Color de fondo, puede recibir valores en formato hexadecimal, RGB, HSL o nombres de colores.

```css
background: blue;
background: #f0f0f0;
background: rgb(240, 240, 240);
background: hsl(0, 0%, 94%);
```

## Border

Define el borde alrededor de un elemento. Puede especificar el ancho, estilo y color del borde.

```css
border: 2px solid black; /* Ancho, estilo y color */
border-width: 2px; /* Ancho del borde */
border-style: solid; /* Estilo del borde (solid, dashed, dotted, none, etc.) */
border-color: black; /* Color del borde */
```

## Outline

Define un contorno alrededor de un elemento, similar al borde pero no afecta el tamaño del elemento ni su posición. Es útil para resaltar elementos, especialmente en estados como `:focus`.

```css
outline: 2px solid blue; /* Ancho, estilo y color */
outline-width: 2px; /* Ancho del contorno */
outline-style: solid; /* Estilo del contorno (solid, dashed, dotted, none
outline-color: blue; /* Color del contorno */
```

## Font-family

Define la familia tipográfica del texto. Puedes especificar una lista de fuentes para que el navegador elija la primera disponible.

```css
font-family: Arial, sans-serif;
font-family: 'Times New Roman', serif;
font-family: System-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
```

## Font-size

Define el tamaño del texto. Puedes usar unidades absolutas (px, pt) o relativas (em, rem, %, vw, vh).

```css
font-size: 16px; /* Tamaño en píxeles */
font-size: 1.5em; /* Tamaño relativo al elemento padre */
font-size: 1.5rem; /* Tamaño relativo al elemento raíz */
font-size: 120%; /* Porcentaje del tamaño del elemento padre */
font-size: 5vw; /* 5% del ancho de la ventana */
font-size: 5vh; /* 5% de la altura de la ventana */
```

## Padding

Define el espacio entre el contenido de un elemento y su borde. Puedes especificar valores para cada lado (top, right, bottom, left) o usar una sola propiedad para todos los lados.

```css
padding: 10px; /* Espacio en todos los lados */
padding: 10px 20px; /* Espacio vertical y horizontal */
padding: 10px 15px 20px 25px; /* Espacio top, right, bottom, left */
```

## Margin

Define el espacio fuera del borde de un elemento, separándolo de otros elementos. Puedes especificar valores para cada lado (top, right, bottom, left) o usar una sola propiedad para todos los lados.

```css
margin: 10px; /* Espacio en todos los lados */
margin: 10px 20px; /* Espacio vertical y horizontal */
margin: 10px 15px 20px 25px; /* Espacio top, right, bottom, left */
margin: auto; /* Centra el elemento horizontalmente si tiene un ancho definido */
```

## Box-sizing

El modelo de caja en CSS se basa en el concepto de que cada elemento se puede considerar como una caja rectangular. La propiedad `box-sizing` permite cambiar la forma en que se calculan el ancho y el alto de estos elementos.

```css
box-sizing: content-box; /* Valor por defecto. El ancho y alto incluyen solo el contenido */
box-sizing: border-box; /* El ancho y alto incluyen el contenido, padding y borde */
```

## Width y Height

Define el ancho y alto de un elemento. Puedes usar unidades absolutas (px, pt) o relativas (%, vw, vh).

```css
width: 100px; /* Ancho en píxeles */
height: 50px; /* Alto en píxeles */
width: 50%; /* Ancho relativo al contenedor padre */
height: 50vh; /* Alto relativo a la altura de la ventana */
width: 80vw; /* Ancho relativo al ancho de la ventana */
height: auto; /* Alto automático según el contenido */
```

## overflow

Controla qué sucede cuando el contenido de un elemento es más grande que su caja. Los valores comunes son:

- `visible`: El contenido desbordado es visible (valor por defecto).
- `hidden`: El contenido desbordado se recorta y no es visible.
- `scroll`: Se añaden barras de desplazamiento para ver el contenido desbordado.
- `auto`: Se añaden barras de desplazamiento solo si es necesario.

```css
overflow: visible; /* Contenido desbordado es visible */
overflow: hidden; /* Contenido desbordado se recorta */
overflow: scroll; /* Siempre muestra barras de desplazamiento */
overflow: auto; /* Muestra barras de desplazamiento solo si es necesario */
```

## text-overflow

Controla cómo se muestra el texto que desborda el contenedor. Comúnmente se usa junto con `white-space: nowrap` y `overflow: hidden` para crear un efecto de texto truncado con puntos suspensivos.

```css
text-overflow: clip; /* Corta el texto que desborda */
text-overflow: ellipsis; /* Muestra puntos suspensivos (...) al final del texto */
white-space: nowrap; /* Evita que el texto se divida en varias líneas */
overflow: hidden; /* Oculta el texto que desborda */
```

## Position

Define el método de posicionamiento de un elemento. Los valores comunes son:

- `static`: Valor por defecto. El elemento sigue el flujo normal del documento.
- `relative`: El elemento se posiciona en relación a su posición original.
- `absolute`: El elemento se posiciona en relación a su contenedor más cercano que no sea `static`.
- `fixed`: El elemento se posiciona en relación a la ventana del navegador y permanece fijo al hacer scroll.
- `sticky`: El elemento se comporta como `relative` hasta que alcanza un punto definido, luego se comporta como `fixed`.

```css
position: static; /* Valor por defecto */
position: relative; /* Posición relativa a su posición original */
position: absolute; /* Posición absoluta respecto a su contenedor */
position: fixed; /* Posición fija respecto a la ventana del navegador */
position: sticky; /* Posición pegajosa */
```

## Top, Right, Bottom, Left

Define la posición de un elemento posicionado (con `relative`, `absolute`, `fixed` o `sticky`). Los valores pueden ser en píxeles, porcentajes u otras unidades.

```css
top: 10px; /* Desplaza el elemento 10px desde la parte superior */
right: 20px; /* Desplaza el elemento 20px desde la parte derecha */
left: 15px; /* Desplaza el elemento 15px desde la parte izquierda */
bottom: 30px; /* Desplaza el elemento 30px desde la parte inferior */
```

## Inset

La propiedad `inset` es una forma abreviada de definir las propiedades `top`, `right`, `bottom` y `left` en un solo lugar. Puedes especificar uno, dos, tres o cuatro valores, y se aplicarán de la siguiente manera:

- Un valor: se aplica a los cuatro lados (top, right, bottom, left).
- Dos valores: el primer valor se aplica a `top` y `bottom`, el segundo a `right` y `left`.
- Tres valores: el primer valor se aplica a `top`, el segundo a `right` y `left`, el tercero a `bottom`.
- Cuatro valores: se aplican a `top`, `right`, `bottom` y `left` respectivamente.

```css
inset: 10px; /* Aplica 10px a top, right, bottom y left */
inset: 10px 20px; /* Aplica 10px a top y bottom, 20px a right y left */
inset: 10px 20px 30px; /* Aplica 10px a top, 20px a right y left, 30px a bottom */
inset: 10px 20px 30px 40px; /* Aplica 10px a top, 20px a right, 30px a bottom, 40px a left */
```

## z-index

Controla el orden de apilamiento de los elementos posicionados (con `relative`, `absolute`, `fixed` o `sticky`). Un valor mayor significa que el elemento estará por encima de los elementos con un valor menor.

Es imporante recordar que `z-index` solo funciona en elementos que tienen una propiedad `position` distinta a `static`. Se recomienda usar valores enteros bajos para evitar problemas de apilamiento. Tambien se recomienda estudiar el contenido de la página a estilar para tener en cuenta la profundidad de los elementos y no usar valores muy altos innecesariamente.

```css
z-index: 1; /* Elemento en el nivel 1 */
z-index: 10; /* Elemento en el nivel 10, estará por encima del nivel 1 */
z-index: 100; /* Elemento en el nivel 100, estará por encima del nivel 10 */
z-index: auto; /* Valor por defecto, el elemento sigue el orden del documento */
```

## Display

Define cómo se muestra un elemento en la página. Los valores comunes son:

- `block`: El elemento se muestra como un bloque, ocupando todo el ancho disponible y comenzando en una nueva línea.
- `inline`: El elemento se muestra en línea con otros elementos, ocupando solo el espacio necesario.
- `inline-block`: Combina características de `inline` y `block`, permitiendo que el elemento tenga un ancho y alto definidos pero se muestre en línea.
- `flex`: Convierte el elemento en un contenedor flexible, permitiendo una distribución dinámica de sus elementos hijos.
- `grid`: Convierte el elemento en un contenedor de cuadrícula, permitiendo una disposición en filas y columnas.
- `none`: El elemento no se muestra en la página (no ocupa espacio).

```css
display: block; /* Elemento como bloque */
display: inline; /* Elemento en línea */
display: inline-block; /* Elemento en línea con características de bloque */
display: flex; /* Contenedor flexible */
display: grid; /* Contenedor de cuadrícula */
display: none; /* El elemento no se muestra */
```

## Opacity

Define la opacidad de un elemento, con valores entre 0 (completamente transparente) y 1 (completamente opaco).

```css
opacity: 1; /* Completamente opaco */
opacity: 0.5; /* 50% de opacidad */
opacity: 0; /* Completamente transparente */
```

## Flex-direction

Define la dirección en la que se disponen los elementos hijos dentro de un contenedor flexible (`display: flex`). Los valores comunes son:

- `row`: Los elementos se disponen en una fila, de izquierda a derecha (valor por defecto).
- `column`: Los elementos se disponen en una columna, de arriba a abajo.
- `row-reverse`: Los elementos se disponen en una fila, de derecha a izquierda.
- `column-reverse`: Los elementos se disponen en una columna, de abajo a arriba.

```css
flex-direction: row; /* Dirección de los elementos en fila (horizontal) */
flex-direction: column; /* Dirección de los elementos en columna (vertical) */
flex-direction: row-reverse; /* Dirección de los elementos en fila inversa */
flex-direction: column-reverse; /* Dirección de los elementos en columna inversa */
```

## Writing-mode

Define la dirección del texto y el flujo de los elementos en un contenedor. Los valores comunes son:

- `horizontal-tb`: El texto se escribe horizontalmente de izquierda a derecha y de arriba a abajo (valor por defecto).
- `vertical-rl`: El texto se escribe verticalmente de arriba a abajo y de derecha a izquierda.
- `vertical-lr`: El texto se escribe verticalmente de arriba a abajo y de izquierda a derecha.
- `sideways-rl`: El texto se escribe de lado, de derecha a izquierda.
- `sideways-lr`: El texto se escribe de lado, de izquierda a derecha.

```css
writing-mode: horizontal-tb; /* Texto horizontal de izquierda a derecha */
writing-mode: vertical-rl; /* Texto vertical de arriba a abajo, derecha a izquierda */
writing-mode: vertical-lr; /* Texto vertical de arriba a abajo, izquierda a derecha */
writing-mode: sideways-rl; /* Texto de lado, derecha a izquierda */
writing-mode: sideways-lr; /* Texto de lado, izquierda a derecha */
```

## Direction

Define la dirección del texto en un contenedor. Los valores comunes son:

- `ltr`: El texto se escribe de izquierda a derecha (valor por defecto).
- `rtl`: El texto se escribe de derecha a izquierda.

```css
direction: ltr; /* Texto de izquierda a derecha */
direction: rtl; /* Texto de derecha a izquierda */
```

## Flex-wrap

Define si los elementos hijos dentro de un contenedor flexible (`display: flex`) deben ajustarse a una nueva línea cuando no caben en una sola línea. Los valores comunes son:

- `nowrap`: Los elementos no se ajustan y permanecen en una sola línea (valor por defecto).
- `wrap`: Los elementos se ajustan a una nueva línea cuando es necesario.
- `wrap-reverse`: Los elementos se ajustan a una nueva línea en orden inverso.

```css
flex-wrap: nowrap; /* No ajusta los elementos, una sola línea */
flex-wrap: wrap; /* Ajusta los elementos a una nueva línea */
flex-wrap: wrap-reverse; /* Ajusta los elementos a una nueva línea en orden inverso */
```

## Flex-flow

Es una propiedad abreviada que combina `flex-direction` y `flex-wrap` en una sola declaración. Permite definir la dirección y el ajuste de los elementos hijos dentro de un contenedor flexible (`display: flex`).

```css
flex-flow: row wrap; /* Dirección de los elementos en fila, ajuste a nueva línea */
flex-flow: column nowrap; /* Dirección de los elementos en columna, sin ajuste */
```

## Flex-grow

Define la capacidad de un elemento hijo dentro de un contenedor flexible (`display: flex`) para crecer y ocupar el espacio disponible. Un valor mayor indica que el elemento puede crecer más en comparación con otros elementos hermanos.

```css
flex-grow: 0; /* El elemento no crece (valor por defecto) */
flex-grow: 1; /* El elemento puede crecer para ocupar el espacio disponible */
flex-grow: 2; /* El elemento puede crecer el doble que un elemento con flex-grow: 1 */
```

## flex-shrink

Define la capacidad de un elemento hijo dentro de un contenedor flexible (`display: flex`) para reducir su tamaño cuando no hay suficiente espacio disponible. Un valor mayor indica que el elemento puede reducirse más en comparación con otros elementos hermanos.

```css
flex-shrink: 1; /* El elemento puede reducir su tamaño (valor por defecto) */
flex-shrink: 0; /* El elemento no se reduce */
flex-shrink: 2; /* El elemento puede reducirse el doble que un elemento con flex-shrink: 1 */
```

## Flex-basis

Define el tamaño inicial de un elemento hijo dentro de un contenedor flexible (`display: flex`) antes de que se aplique el crecimiento o la reducción. Puede usar unidades absolutas (px, %, etc.) o relativas (auto).

```css
flex-basis: auto; /* Tamaño basado en el contenido (valor por defecto) */
flex-basis: 100px; /* Tamaño inicial de 100 píxeles */
flex-basis: 50%; /* Tamaño inicial del 50% del contenedor padre */
flex-basis: 0; /* Tamaño inicial de 0, el elemento crecerá o se reducirá según flex-grow y flex-shrink */
```

## Flex

Es una propiedad abreviada que combina `flex-grow`, `flex-shrink` y `flex-basis` en una sola declaración. Permite definir cómo un elemento hijo dentro de un contenedor flexible (`display: flex`) puede crecer, reducirse y su tamaño inicial.

```css
flex: 1; /* El elemento puede crecer para ocupar el espacio disponible, no se reduce, tamaño inicial basado en el contenido */
flex: 2 1 100px; /* El elemento puede crecer el doble que otros, puede reducirse, tamaño inicial de 100 píxeles */
flex: 0 0 auto; /* El elemento no crece ni se reduce, tamaño inicial basado en el contenido */
```

## Order 

Define el orden en que los elementos hijos dentro de un contenedor flexible (`display: flex`) se muestran. Los elementos con un valor de `order` menor se muestran antes que los elementos con un valor mayor. El valor por defecto es 0.

```css
order: 0; /* Orden por defecto */
order: 1; /* El elemento se muestra después de los elementos con order: 0 */
order: -1; /* El elemento se muestra antes de los elementos con order: 0 */
```

## Justify-content

Define cómo se distribuyen los elementos hijos a lo largo del eje principal dentro de un contenedor flexible (`display: flex`). Los valores comunes son:

- `flex-start`: Los elementos se alinean al inicio del contenedor (valor por defecto).
- `flex-end`: Los elementos se alinean al final del contenedor.
- `center`: Los elementos se centran en el contenedor.
- `space-between`: Los elementos se distribuyen con espacio igual entre ellos.
- `space-around`: Los elementos se distribuyen con espacio igual alrededor de ellos.
- `space-evenly`: Los elementos se distribuyen con espacio igual entre ellos y alrededor de ellos.

```css
justify-content: flex-start; /* Alinea los elementos al inicio del contenedor */
justify-content: flex-end; /* Alinea los elementos al final del contenedor */
justify-content: center; /* Centra los elementos en el contenedor */
justify-content: space-between; /* Distribuye los elementos con espacio igual entre ellos */
justify-content: space-around; /* Distribuye los elementos con espacio igual alrededor de ellos */
justify-content: space-evenly; /* Distribuye los elementos con espacio igual entre y alrededor de ellos */
```

## Gap

Define el espacio entre los elementos hijos dentro de un contenedor flexible (`display: flex`) o de cuadrícula (`display: grid`). Puedes especificar un valor único para el espacio tanto en filas como en columnas, o dos valores separados para filas y columnas.

```css
gap: 10px; /* Espacio de 10px entre filas y columnas */
gap: 10px 20px; /* Espacio de 10px entre filas y 20px entre columnas */
```

## Border-radius

Define el radio de las esquinas de un elemento, permitiendo crear bordes redondeados. Puedes especificar un valor único para todas las esquinas o valores separados para cada esquina (top-left, top-right, bottom-right, bottom-left).

```css
border-radius: 10px; /* Bordes redondeados con un radio de 10px en todas las esquinas */
border-radius: 10px 20px; /* Bordes redondeados con un radio de 10px en las esquinas superiores y 20px en las inferiores */
border-radius: 10px 20px 30px 40px; /* Bordes redondeados con radios específicos para cada esquina (top-left, top-right, bottom-right, bottom-left) */
border-radius: 50%; /* Crea un círculo o elipse si el ancho y alto son iguales */
```

## grid-template-columns

Define la estructura de las columnas en un contenedor de cuadrícula (`display: grid`). Puedes especificar el tamaño de cada columna utilizando unidades absolutas (px, %, etc.) o relativas (fr, auto).

```css
grid-template-columns: 100px 200px 100px; /* Tres columnas con tamaños específicos */
grid-template-columns: 1fr 2fr 1fr; /* Tres columnas con proporciones relativas */
grid-template-columns: repeat(3, 1fr); /* Tres columnas con el mismo tamaño */
grid-template-columns: auto auto auto; /* Tres columnas que se ajustan al contenido */
```

## grid-template-rows

Define la estructura de las filas en un contenedor de cuadrícula (`display: grid`). Puedes especificar el tamaño de cada fila utilizando unidades absolutas (px, %, etc.) o relativas (fr, auto).

```css
grid-template-rows: 100px 200px 100px; /* Tres filas con tamaños específicos */
grid-template-rows: 1fr 2fr 1fr; /* Tres filas con proporciones relativas */
grid-template-rows: repeat(3, 1fr); /* Tres filas con el mismo tamaño */
grid-template-rows: auto auto auto; /* Tres filas que se ajustan al contenido */
```

## grid-auto-rows

Define el tamaño de las filas que se crean automáticamente en un contenedor de cuadrícula (`display: grid`) cuando se agregan más elementos de los que caben en las filas definidas por `grid-template-rows`. Puedes especificar el tamaño utilizando unidades absolutas (px, %, etc.) o relativas (fr, auto).

```css
grid-auto-rows: 100px; /* Todas las filas automáticas tendrán una altura de 100px */
grid-auto-rows: 1fr; /* Todas las filas automáticas ocuparán el mismo espacio disponible */
grid-auto-rows: auto; /* Todas las filas automáticas se ajustarán al contenido */
```

## grid-column-gap y grid-row-gap

Define el espacio entre las columnas y filas en un contenedor de cuadrícula (`display: grid`). Puedes especificar valores separados para el espacio entre columnas y filas.

```css
grid-column-gap: 20px; /* Espacio de 20px entre columnas */
grid-row-gap: 10px; /* Espacio de 10px entre filas */
grid-column-gap: 20px; /* Espacio de 20px entre columnas */
grid-row-gap: 10px; /* Espacio de 10px entre filas */
```

## grid-column-start - grid-column-end

Define la línea de inicio de una columna para un elemento dentro de un contenedor de cuadrícula (`display: grid`). Puedes especificar el número de línea o usar palabras clave como `span` para indicar cuántas columnas debe abarcar el elemento.

```css
grid-column-start: 1; /* El elemento comienza en la primera línea de columna */
grid-column-end: 3; /* El elemento termina en la tercera línea de columna */
grid-column-start: span 2; /* El elemento abarca dos columnas */
grid-column-end: span 2; /* El elemento abarca dos columnas */
```

## grid-template-areas y grid-area

Define áreas nombradas dentro de un contenedor de cuadrícula (`display: grid`) y asigna elementos a esas áreas. Esto facilita la organización y el diseño de la cuadrícula.

```css
grid-template-areas: 
  "header header header"
  "sidebar content content"
  "footer footer footer"; /* Define áreas nombradas en la cuadrícula */
grid-area: header; /* Asigna un elemento al área "header" */
grid-area: sidebar; /* Asigna un elemento al área "sidebar" */
grid-area: content; /* Asigna un elemento al área "content" */
grid-area: footer; /* Asigna un elemento al área "footer" */
```