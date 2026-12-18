# 3 Tablas

Las tablas se utilizan para mostrar información organizada en filas y columnas.

## Estructura básica

Los elementos principales de una tabla son:

- `table`: crea la tabla.
- `tr`: representa una fila (*table row*).
- `th`: representa una celda de encabezado (*table header*).
- `td`: representa una celda de datos (*table data*).

Para que los bordes sean visibles en los ejemplos, se utiliza el atributo `border="1"` en la etiqueta `<table>`.

```html linenums="1"
<table border="1">
  <tr>
    <th>Nombre</th>
    <th>Curso</th>
  </tr>
  <tr>
    <td>Ana</td>
    <td>1º DAM</td>
  </tr>
  <tr>
    <td>Juan</td>
    <td>1º DAM</td>
  </tr>
</table>
```

## Unir celdas horizontalmente

Para unir varias celdas situadas en la misma fila se utiliza el atributo `colspan`.

El número indicado representa cuántas columnas ocupa la celda.

```html linenums="1"
<table border="1">
  <tr>
    <th colspan="2">Datos del estudiante</th>
  </tr>
  <tr>
    <th>Nombre</th>
    <th>Curso</th>
  </tr>
  <tr>
    <td>Lucía</td>
    <td>1º DAM</td>
  </tr>
</table>
```

En este ejemplo, la primera celda ocupa dos columnas. Por tanto, no se añaden dos `th` independientes en esa fila.

```text
Datos del estudiante
--------------------
Nombre | Curso
Lucía  | 1º DAM
```

## Unir celdas verticalmente

Para unir varias celdas situadas en filas consecutivas se utiliza el atributo `rowspan`.

El número indicado representa cuántas filas ocupa la celda.

```html linenums="1"
<table border="1">
  <tr>
    <th>Curso</th>
    <th>Alumno</th>
  </tr>
  <tr>
    <td rowspan="2">1º DAM</td>
    <td>Ana</td>
  </tr>
  <tr>
    <td>Juan</td>
  </tr>
</table>
```

En este caso, la celda `1º DAM` ocupa dos filas. La segunda fila no incluye una celda nueva para el curso.

```text
Curso | Alumno
1º DAM | Ana
       | Juan
```

## Combinar `rowspan` y `colspan`

También es posible combinar ambos atributos.

```html linenums="1"
<table border="1">
  <tr>
    <th rowspan="2">Asignatura</th>
    <th colspan="2">Nota</th>
  </tr>
  <tr>
    <th>Teoría</th>
    <th>Práctica</th>
  </tr>
  <tr>
    <td>Lenguajes de marcas</td>
    <td>8</td>
    <td>9</td>
  </tr>
</table>
```

- `rowspan="2"` une una celda verticalmente, ocupando dos filas.
- `colspan="2"` une una celda horizontalmente, ocupando dos columnas.

!!! tip "Recuerda"

    - `colspan` une celdas **horizontalmente**.
    - `rowspan` une celdas **verticalmente**.
    - No hay que contar como una celda independiente la posición que ya ocupa una celda combinada.
