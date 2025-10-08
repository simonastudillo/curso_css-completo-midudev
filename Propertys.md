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