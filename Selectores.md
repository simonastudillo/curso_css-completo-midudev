# Selectores

## Etiquetas

Se utiliza el nombre de la etiqueta HTML como selector, esto aplicará el estilo a todos los elementos de ese tipo en el documento.

```css
h1 {
   color: blue;
}
```

## Clases

Se utiliza un punto (`.`) seguido del nombre de la clase. Esto aplicará el estilo a todos los elementos que tengan esa clase.

```css
.link {
   color: red;
}
```

## IDs

Se utiliza un símbolo de almohadilla (`#`) seguido del nombre del ID. Esto aplicará el estilo al elemento que tenga ese ID. Los IDs deben ser únicos dentro de un documento HTML.

```css
#header {
   background: gray;
}
```


## pseudo-clases

Se utiliza dos puntos (`:`) seguido del nombre de la pseudo-clase. Esto aplicará el estilo a un estado específico de un elemento.

Algunos de los estados más comunes son:
- `:hover`: cuando el usuario pasa el cursor sobre el elemento.
- `:visited`: cuando el usuario ha visitado el enlace.
- `:active`: cuando el usuario está haciendo clic en el elemento.
- `:focus`: cuando el elemento está enfocado, por ejemplo, al hacer clic en un campo de formulario o al navegar con el teclado.
- `:first-child`: selecciona el primer hijo de un elemento padre.
- `:last-child`: selecciona el último hijo de un elemento padre.
- `:nth-child(n)`: selecciona el enésimo hijo de un elemento padre, donde `n` puede ser un número, una palabra clave (como `odd` o `even`), o una fórmula (como `2n+1`).

```css
a:hover {
   color: green;
}
a:visited {
   color: purple;
}
a:active {
   color: orange;
}
```

## Combinadores

Los combinadores permiten seleccionar elementos en función de su relación con otros elementos en el árbol DOM.

- **Combinador de descendencia (espacio)**: Selecciona todos los elementos que son descendientes de un elemento específico.

```css
div p {
   color: blue;
}
```

- **Combinador de hijo directo (`>`)**: Selecciona todos los elementos que son hijos directos de un elemento específico.

```css
div > p {
   color: blue;
}
```

- **Combinador de hermano adyacente (`+`)**: Selecciona un elemento que es el siguiente hermano inmediato de otro elemento.

```css
h1 + p {
   color: red;
}
```

- **Combinador de hermanos generales (`~`)**: Selecciona todos los elementos que son hermanos de otro elemento, no necesariamente adyacentes.

```css
h1 ~ p {
   color: green;
}
```

## Especificidad

La especificidad es un conjunto de reglas que los navegadores utilizan para determinar qué estilos aplicar a un elemento cuando hay múltiples reglas que podrían aplicarse. La especificidad se calcula en función de los tipos de selectores utilizados en una regla CSS.

La especificidad se calcula de la siguiente manera:

- **Selectores de ID**: Tienen la mayor especificidad. Cada selector de ID cuenta como 100 puntos.
- **Selectores de clase, atributos y pseudo-clases**: Tienen una especificidad media. Cada uno de estos selectores cuenta como 10 puntos.
- **Selectores de tipo (etiquetas) y pseudo-elementos**: Tienen la menor especificidad. Cada uno de estos selectores cuenta como 1 punto.
- **Selectores universales (`*`), combinadores (`+`, `>`, `~`, espacio) y negación (`:not()`)**: No contribuyen a la especificidad.
- **Estilos en línea**: Tienen la mayor especificidad posible, contando como 1000 puntos.

Cuando múltiples reglas CSS se aplican a un mismo elemento, la regla con la mayor especificidad prevalece. Si dos reglas tienen la misma especificidad, la que aparece más tarde en el código CSS tendrá prioridad.