# Modelo de la caja (Box Model)

El modelo de la caja es un concepto fundamental en CSS que describe cómo se estructuran y se representan los elementos HTML en la página web. Cada elemento se representa como una caja rectangular que consta de cuatro áreas principales: contenido, padding (relleno), border (borde) y margin (margen). Estas áreas se apilan una sobre otra, desde el interior hacia el exterior.

## Display: inline

Los elementos con `display: inline` no comienzan en una nueva línea y solo ocupan el espacio necesario para su contenido. No respetan las propiedades de `width` y `height`, pero sí aplican `padding`, `border` y `margin` horizontalmente.

## Display: block

Los elementos con `display: block` comienzan en una nueva línea y ocupan todo el ancho disponible de su contenedor. Respetan las propiedades de `width` y `height`, así como `padding`, `border` y `margin` en todas las direcciones.

## Display: inline-block

Los elementos con `display: inline-block` combinan características de los elementos `inline` y `block`. No comienzan en una nueva línea (como los `inline`), pero respetan las propiedades de `width`, `height`, `padding`, `border` y `margin` (como los `block`).

## Display: flex

Establece como se distribuyen los elementos hijos dentro de un contenedor flexible. Los elementos hijos se alinean en una fila o columna, y el espacio entre ellos se puede distribuir de manera uniforme o según las necesidades del diseño. Puede determinar la dirección del eje principal (horizontal o vertical), la alineación de los elementos y cómo se distribuye el espacio disponible.

```css
display: flex; /* Contenedor flexible */
flex-direction: row; /* Dirección de los elementos en fila (horizontal) */
flex-direction: column; /* Dirección de los elementos en columna (vertical) */
flex-direction: row-reverse; /* Dirección de los elementos en fila inversa */
flex-direction: column-reverse; /* Dirección de los elementos en columna inversa */
justify-content: center; /* Centra los elementos en el eje principal */
align-items: center; /* Centra los elementos en el eje transversal */
```

## Box-sizing

La propiedad `box-sizing` permite controlar cómo se calculan el ancho y el alto de un elemento. Los valores más comunes son:

- `content-box`: Este es el valor por defecto. El ancho y el alto se aplican solo al contenido, y el padding y el border se añaden al tamaño total de la caja.
- `border-box`: El ancho y el alto incluyen el padding y el border, lo que facilita el diseño de elementos con un tamaño fijo.

```css
box-sizing: content-box; /* Valor por defecto */
box-sizing: border-box; /* Incluye padding y border en el tamaño total */
```

## Desbordamiento (Overflow)

Cuando una caja tiene un tamaño fijo y su contenido es más grande que la caja, puede ocurrir un desbordamiento. La propiedad `overflow` controla qué sucede cuando el contenido de un elemento es más grande que su caja. Los valores comunes son:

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


## Position absolute y relative

La propiedad `position` define el método de posicionamiento de un elemento. Si un elemento hijo tiene un `position: absolute`, se posicionará en relación a su contenedor padre más cercano que tenga una posición distinta a `static`. Si el contenedor padre tiene `position: relative`, el hijo se posicionará en relación a ese contenedor.

- En este ejemplo el contener `child` se posiciona 10px desde la parte superior y 20px desde la izquierda del contenedor `parent`.
```css
.parent {
  position: relative; /* Contenedor padre con posición relativa */
}
.child {
  position: absolute; /* Elemento hijo con posición absoluta */
  top: 10px; /* Posicionado 10px desde la parte superior del contenedor padre */
  left: 20px; /* Posicionado 20px desde la parte izquierda del contenedor padre */
}
```

- En este ejemplo el contener `child` se posiciona 10px desde la parte superior y 20px desde la izquierda de la ventana del navegador, ya que el contenedor `parent` tiene `position: static` (valor por defecto).
```css
.parent {
  position: static; /* Contenedor padre con posición estática */
}
.child {
  position: absolute; /* Elemento hijo con posición absoluta */
  top: 10px; /* Posicionado 10px desde la parte superior del contenedor padre */
  left: 20px; /* Posicionado 20px desde la parte izquierda del contenedor padre */
}
```

### Centrar un elemento usando position absolute

Para centrar un elemento dentro de su contenedor usando `position: absolute`, puedes utilizar las propiedades `top`, `left`, `right`, `bottom` junto con `margin: auto`. Aquí tienes un ejemplo:

```css
.parent {
  position: relative; /* Contenedor padre con posición relativa */
  width: 300px; /* Ancho del contenedor */
  height: 200px; /* Alto del contenedor */
  border: 1px solid #000; /* Borde para visualizar el contenedor */
}
.child {
  position: absolute; /* Elemento hijo con posición absoluta */
  top: 0; /* Posicionado en la parte superior del contenedor padre */
  left: 0; /* Posicionado en la parte izquierda del contenedor padre */
  right: 0; /* Posicionado en la parte derecha del contenedor padre */
  bottom: 0; /* Posicionado en la parte inferior del contenedor padre */
  margin: auto; /* Centrado automático */
  width: 100px; /* Ancho del elemento hijo */
  height: 50px; /* Alto del elemento hijo */
  background-color: lightblue; /* Color de fondo para visualizar el elemento hijo */
}
```

## Box-model usando Flexbox

Flexbox es un modelo de diseño en CSS que facilita la distribución y alineación de elementos dentro de un contenedor flexible. A diferencia del modelo de caja tradicional, Flexbox permite una mayor flexibilidad y control sobre la disposición de los elementos, especialmente en diseños responsivos.

### Propiedades principales de Flexbox

- `display: flex;`: Define un contenedor flexible (padre).
- `flex-direction`: Define la dirección en la que se colocan los elementos hijos (filas o columnas).
- `flex-wrap`: Controla si los elementos hijos deben ajustarse a múltiples líneas o no.
- `justify-content`: Alinea los elementos hijos a lo largo del eje principal (horizontal o vertical).
- `align-items`: Alinea los elementos hijos a lo largo del eje transversal (perpendicular al eje principal).
- `align-content`: Alinea las líneas de elementos hijos cuando hay espacio adicional en el contenedor.
- `gap`: Define el espacio entre los elementos hijos.

### Ejemplos de uso de Flexbox


- En este ejemplo, los elementos hijos se distribuyen uniformemente a lo largo del eje principal (horizontal) dentro del contenedor padre.

```css
.parent {
   display: flex; /* Contenedor flexible */
   flex-direction: row; /* Dirección de los elementos en fila (horizontal) - Eje principal */
   width: 250px;
   height: 400px;
   justify-content: flex-start; /* Alinea los elementos al inicio del contenedor */
}
.child {
   height: 50px;
   width: 50px;
   background-color: lightblue; /* Color de fondo para visualizar el elemento hijo */
}
```

```html
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
</div>
```

- En este ejemplo, los elementos hijos se distribuyen en una fila y se alinean al final del contenedor padre.

```css
.parent {
   display: flex; /* Contenedor flexible */
   flex-direction: row; /* Dirección de los elementos en fila (horizontal) - Eje principal */
   width: 250px;
   height: 400px;
   justify-content: flex-end; /* Alinea los elementos al final del contenedor */
}
.child {
   height: 50px;
   width: 50px;
   background-color: lightblue; /* Color de fondo para visualizar el elemento hijo */
}
```

```html
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
</div>
```

- En este ejemplo, los elementos hijos se distribuyen en una fila y se centran horizontalmente dentro del contenedor padre.

```css
.parent {
   display: flex; /* Contenedor flexible */
   flex-direction: row; /* Dirección de los elementos en fila (horizontal) - Eje principal */
   width: 250px;
   height: 400px;
   justify-content: center; /* Centra los elementos en el eje principal */
}
.child {
   height: 50px;
   width: 50px;
   background-color: lightblue; /* Color de fondo para visualizar el elemento hijo */
}
```

````html
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
</div>
````

- En este ejemplo, los elementos hijos se distribuyen en una fila y se espacian uniformemente dentro del contenedor padre.

```css
.parent {
   display: flex; /* Contenedor flexible */
   flex-direction: row; /* Dirección de los elementos en fila (horizontal) - Eje principal */
   width: 250px;
   height: 400px;
   justify-content: space-around; /* Distribuye el espacio alrededor de los elementos en el eje principal */
}
.child {
   height: 50px;
   width: 50px;
   background-color: lightblue; /* Color de fondo para visualizar el elemento hijo */
}
```

```html
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
</div>
```

- En este ejemplo, los elementos hijos se distribuyen en una fila y el espacio entre ellos se reparte uniformemente dentro del contenedor padre.

```css
.parent {
   display: flex; /* Contenedor flexible */
   flex-direction: row; /* Dirección de los elementos en fila (horizontal) - Eje principal */
   width: 250px;
   height: 400px;
   justify-content: space-between; /* Distribuye el espacio entre los elementos en el eje principal */
}
.child {
   height: 50px;
   width: 50px;
   background-color: lightblue; /* Color de fondo para visualizar el elemento hijo */
}
```

```html
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
</div>
```

- En este ejemplo, los elementos hijos se distribuyen en una fila y el espacio entre ellos se reparte uniformemente dentro del contenedor padre, dejando el primer y último elemento alineados con los bordes del contenedor.

```css
.parent {
   display: flex; /* Contenedor flexible */
   flex-direction: row; /* Dirección de los elementos en fila (horizontal) - Eje principal */
   width: 250px;
   height: 400px;
   justify-content: space-evenly; /* Distribuye el espacio de manera uniforme entre y alrededor de los elementos en el eje principal */
}
.child {
   height: 50px;
   width: 50px;
   background-color: lightblue; /* Color de fondo para visualizar el elemento hijo */
}
```

```html
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
</div>
```

- En este ejemplo, los elementos hijos se distribuyen en una fila con un espacio fijo de 20px entre ellos dentro del contenedor padre.

```css
.parent {
   display: flex; /* Contenedor flexible */
   flex-direction: row; /* Dirección de los elementos en fila (horizontal) - Eje principal */
   width: 250px;
   height: 400px;
   justify-content: flex-start; /* Alinea los elementos al inicio del contenedor */
   gap: 20px; /* Espacio de 20px entre los elementos hijos */
}
.child {
   height: 50px;
   width: 50px;
   background-color: lightblue; /* Color de fondo para visualizar el elemento hijo */
}
```

```html
<div class="parent">
  <div class="child">1</div>
  <div class="child">2</div>
  <div class="child">3</div>
</div>
```

## Uso de Grid

CSS Grid es un sistema de diseño bidimensional que permite crear layouts complejos de manera sencilla y eficiente. A diferencia de Flexbox, que es unidimensional (trabaja en una sola dirección a la vez), Grid permite trabajar tanto en filas como en columnas simultáneamente.

Grid se diferencia de Flexbox en que está diseñado para manejar tanto filas como columnas, lo que lo hace ideal para crear layouts más complejos y estructurados. Mientras que Flexbox es excelente para alinear elementos en una sola dimensión (ya sea horizontal o vertical), Grid permite definir áreas específicas en una cuadrícula, facilitando la creación de diseños más elaborados.

Grid nos ayuda a crear estructuras de diseño más complejas y controladas, facilitando la alineación y distribución de los elementos en una cuadrícula, un ejemplo popular hoy en día son los bentoGrids, los cuales permiten organizar contenido en una cuadrícula visualmente atractiva y funcional.

Los elementos pueden tener un tamaño fijo o adaptativo, y se pueden posicionar en cualquier celda de la cuadrícula, lo que ofrece una gran flexibilidad para diseñar interfaces de usuario.

Se recomiendo usar fracciones (fr) para definir el tamaño de las filas y columnas, ya que permiten distribuir el espacio disponible de manera proporcional entre los elementos de la cuadrícula.

### Propiedades principales de CSS Grid

- `display: grid;`: Define un contenedor de cuadrícula (grid).
- `grid-template-columns`: Define el número y tamaño de las columnas en la cuadrícula.
- `grid-template-rows`: Define el número y tamaño de las filas en la cuadrícula.
- `grid-gap` o `gap`: Define el espacio entre filas y columnas.
- `grid-column`: Define en qué columna(s) se posiciona un elemento.
- `grid-row`: Define en qué fila(s) se posiciona un elemento.
- `justify-items`: Alinea los elementos dentro de sus celdas a lo largo del eje horizontal.
- `align-items`: Alinea los elementos dentro de sus celdas a lo largo del eje vertical.
- `justify-content`: Alinea todo el grid dentro del contenedor a lo largo del eje horizontal.
- `align-content`: Alinea todo el grid dentro del contenedor a lo largo del eje vertical.
