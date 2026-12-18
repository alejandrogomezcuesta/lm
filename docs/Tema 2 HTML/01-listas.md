# 1 Listas en HTML

HTML ofrece dos tipos principales de listas:

- Las listas desordenadas muestran elementos con viñetas.
- Las listas ordenadas muestran elementos numerados.

## Listas desordenadas

Una lista desordenada se crea con `<ul>` y cada elemento se escribe con `<li>`.

```html linenums="1"
<ul>
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>
```

**Visualización:**

<ul>
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

Cada navegador utiliza normalmente una viñeta circular de relleno llamada `disc`. Para cambiarla, se usa la propiedad CSS `list-style-type`.

### Viñeta de disco

```html linenums="1"
<ul style="list-style-type: disc">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>
```

**Visualización:**

<ul style="list-style-type: disc">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

### Viñeta cuadrada

```html linenums="1"
<ul style="list-style-type: square">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>
```

**Visualización:**

<ul style="list-style-type: square">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

### Viñeta circular

```html linenums="1"
<ul style="list-style-type: circle">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>
```

**Visualización:**

<ul style="list-style-type: circle">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

### Sin viñetas

```html linenums="1"
<ul style="list-style-type: none">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>
```

**Visualización:**

<ul style="list-style-type: none">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

Las opciones de viñeta más utilizadas son `disc`, `circle`, `square` y `none`.

## Listas ordenadas

Una lista ordenada se crea con `<ol>`. Sus elementos se numeran automáticamente.

```html linenums="1"
<ol>
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<ol>
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

Para cambiar la numeración se puede usar `list-style-type`.

### Números decimales

Es el formato predeterminado:

```html linenums="1"
<ol style="list-style-type: decimal">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<ol style="list-style-type: decimal">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

### Números decimales con dos cifras

El formato `decimal-leading-zero` añade un cero delante de los números de una sola cifra:

```html linenums="1"
<ol style="list-style-type: decimal-leading-zero">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<ol style="list-style-type: decimal-leading-zero">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

### Letras minúsculas

```html linenums="1"
<ol style="list-style-type: lower-alpha">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<ol style="list-style-type: lower-alpha">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

### Letras mayúsculas

La opción `upper-alpha` muestra los elementos con letras mayúsculas:

```html linenums="1"
<ol style="list-style-type: upper-alpha">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<ol style="list-style-type: upper-alpha">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

### Números romanos en minúsculas

```html linenums="1"
<ol style="list-style-type: lower-roman">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<ol style="list-style-type: lower-roman">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

También se puede utilizar `upper-roman` para mostrar números romanos en mayúsculas:

```html linenums="1"
<ol style="list-style-type: upper-roman">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<ol style="list-style-type: upper-roman">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

## Otras opciones de las listas

Se puede comenzar una lista numerada por otro número:

```html linenums="1"
<ol start="5">
  <li>Quinto elemento</li>
  <li>Sexto elemento</li>
  <li>Séptimo elemento</li>
</ol>
```

**Visualización:**

<ol start="5">
  <li>Quinto elemento</li>
  <li>Sexto elemento</li>
  <li>Séptimo elemento</li>
</ol>

También se puede invertir el orden:

```html linenums="1"
<ol reversed>
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<ol reversed>
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

## Ejemplo completo

Este ejercicio muestra varios estilos de listas similares a los del ejemplo gráfico:

```html linenums="1"
<h2>Listas desordenadas</h2>

<p>Disco</p>
<ul style="list-style-type: disc">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

<p>Cuadrado</p>
<ul style="list-style-type: square">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

<p>Círculo</p>
<ul style="list-style-type: circle">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

<h2>Listas ordenadas</h2>

<p>Decimales con ceros iniciales</p>
<ol style="list-style-type: decimal-leading-zero">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

<p>Números romanos en minúsculas</p>
<ol style="list-style-type: lower-roman">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>
```

**Visualización:**

<h2>Listas desordenadas</h2>

<p>Disco</p>
<ul style="list-style-type: disc">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

<p>Cuadrado</p>
<ul style="list-style-type: square">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

<p>Círculo</p>
<ul style="list-style-type: circle">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ul>

<h2>Listas ordenadas</h2>

<p>Decimales con ceros iniciales</p>
<ol style="list-style-type: decimal-leading-zero">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

<p>Números romanos en minúsculas</p>
<ol style="list-style-type: lower-roman">
  <li>Primer elemento</li>
  <li>Segundo elemento</li>
  <li>Tercer elemento</li>
</ol>

!!! tip "Recuerda"

    - `<ul>` crea una lista desordenada.
    - `<ol>` crea una lista ordenada.
    - `<li>` crea cada elemento de la lista.
    - `disc`, `circle` y `square` cambian las viñetas de una lista desordenada.
    - `decimal-leading-zero` muestra números con ceros a la izquierda.
    - `lower-alpha` y `upper-alpha` muestran letras minúsculas y mayúsculas.
    - `lower-roman` y `upper-roman` muestran números romanos.
