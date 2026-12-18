# 4 Ejercicios de tablas

Crea una tabla HTML que represente el horario de clase de un alumno del instituto.

## Ejercicio 1

![](tabla-celdas.png)

## Ejercicio 2

![](tablas-desayuno.png)

## Ejercicio 3. Horario

### Requisitos

- Usa una tabla con el atributo `border="1"`.
- La primera fila debe contener los encabezados de la tabla: horas o tramos horarios y los días de la semana.
- Debes incluir al menos cinco filas correspondientes a las horas de clase.
- Escribe las asignaturas del horario real en las celdas correspondientes.
- Añade una celda vertical con el texto **Recreo**.
- La celda **Recreo** debe ocupar todas las filas de la tabla mediante el atributo `rowspan`.

### Ejemplo de estructura

La distribución puede ser parecida a esta:

| Hora | Lunes | Martes | Miércoles | Jueves | Viernes | Recreo |
|---|---|---|---|---|---|---|
| 08:00-09:00 | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA | Recreo |
| 09:00-10:00 | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA |  |
| 10:00-11:00 | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA |  |
| 11:00-11:30 | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA |  |
| 11:30-12:30 | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA | ASIGNATURA |  |


### Posible vista de la solución

![](tablas-horario.png)


### Estructura HTML inicial

```html linenums="1"
<table border="1">
  <tr>
    <th>Hora</th>
    <th>Lunes</th>
    <th>Martes</th>
    <th>Miércoles</th>
    <th>Jueves</th>
    <th>Viernes</th>
    <th>Recreo</th>
  </tr>
  <tr>
    <td>08:00-09:00</td>
    <td>ASIGNATURA</td>
    <td>ASIGNATURA</td>
    <td>ASIGNATURA</td>
    <td>ASIGNATURA</td>
    <td>ASIGNATURA</td>
    <td rowspan="5">Recreo</td>
  </tr>
  <tr>
    <td>09:00-10:00</td>
    <td>ASIGNATURA</td>
    <td>ASIGNATURA</td>
    <td>ASIGNATURA</td>
    <td>ASIGNATURA</td>
    <td>ASIGNATURA</td>
  </tr>
  <!-- Completa las filas restantes -->
</table>
```

!!! tip "Pista"

    Utiliza `rowspan="5"` para que una celda ocupe las cinco filas del horario. Recuerda que no se debe añadir otra celda en las filas siguientes para la columna del recreo.

    También puedes modificar los horarios y asignaturas para adaptarlos a tu curso real.
