# 6 Formularios

Puedes ver más acerca de formularios en la web de [w3schools](https://www.w3schools.com/html/html_forms.asp).

## ¿Qué es un formulario?

Un formulario permite recoger información escrita por el usuario: nombres, contraseñas, correos electrónicos, opciones y comentarios. El contenido se agrupa dentro de la etiqueta `<form>`.

```html
<form>
    <!-- Campos del formulario -->
</form>
```

Cada dato se introduce normalmente mediante un elemento `<input>`, y se identifica con el atributo `name`.

```html
<label for="nombre">Nombre:</label>
<input type="text" id="nombre" name="nombre">
```

La etiqueta `<label>` describe el campo y mejora la accesibilidad. Sus atributos `for` e `id` deben tener el mismo valor.

## Elementos básicos del formulario

El atributo `action` indica el archivo o dirección que recibirá los datos. El atributo `method` indica la forma de enviarlos:

- `method="get"`: envía los datos en la URL.
- `method="post"`: envía los datos en el cuerpo de la petición y es adecuada para información más privada.
- `<input type="submit">`: crea un botón para enviar el formulario.
- `<input type="reset">`: restaura los valores iniciales.

```html
<form action="procesar.php" method="post">
    <label for="nombre">Nombre:</label>
    <input type="text" id="nombre" name="nombre">

    <input type="submit" value="Enviar">
    <input type="reset" value="Borrar">
</form>
```

## Tipos de `<input>`

HTML proporciona diferentes tipos de campos según el dato que se desea introducir.

| Tipo | Uso | Ejemplo |
|---|---|---|
| `text` | Texto corto | `<input type="text" name="nombre">` |
| `password` | Contraseña oculta | `<input type="password" name="clave">` |
| `email` | Dirección de correo | `<input type="email" name="correo">` |
| `number` | Número | `<input type="number" name="edad">` |
| `date` | Fecha | `<input type="date" name="nacimiento">` |
| `color` | Selección de color | `<input type="color" name="color">` |
| `checkbox` | Varias opciones posibles | `<input type="checkbox" name="deporte">` |
| `radio` | Una opción entre varias | `<input type="radio" name="curso" value="1">` |
| `file` | Subir un archivo | `<input type="file" name="archivo">` |

## Texto y contraseña

Los atributos `placeholder`, `value` y `required` permiten, respectivamente, mostrar una ayuda, asignar un valor inicial y exigir que el campo se complete.

```html
<form>
    <label for="usuario">Usuario:</label>
    <input type="text" id="usuario" name="usuario"
           placeholder="Tu nombre de usuario" required>

    <label for="clave">Contraseña:</label>
    <input type="password" id="clave" name="clave" required>

    <input type="submit" value="Entrar">
</form>
```

## Correo electrónico y número

```html
<form>
    <label for="correo">Correo electrónico:</label>
    <input type="email" id="correo" name="correo" required>

    <label for="edad">Edad:</label>
    <input type="number" id="edad" name="edad"
           min="1" max="120">

    <input type="submit" value="Enviar">
</form>
```

Los atributos `min` y `max` limitan el intervalo permitido en campos numéricos.

## Casillas de verificación

Las casillas permiten marcar una o varias opciones. Conviene darles el mismo nombre solo si representan datos relacionados, aunque cada opción tenga un valor distinto.

```html
<p>Selecciona tus aficiones:</p>

<input type="checkbox" id="lectura" name="aficiones" value="lectura">
<label for="lectura">Lectura</label>

<input type="checkbox" id="cine" name="aficiones" value="cine">
<label for="cine">Cine</label>

<input type="checkbox" id="musica" name="aficiones" value="musica">
<label for="musica">Música</label>
```

## Botones de opción

Los botones de tipo `radio` permiten elegir una sola opción dentro de un mismo grupo. Todas las opciones deben tener el mismo atributo `name`.

```html
<p>¿Cuál es tu nivel de estudios?</p>

<input type="radio" id="eso" name="estudios" value="eso">
<label for="eso">ESO</label>

<input type="radio" id="bachillerato" name="estudios" value="bachillerato">
<label for="bachillerato">Bachillerato</label>

<input type="radio" id="universidad" name="estudios" value="universidad">
<label for="universidad">Universidad</label>
```

## Área de texto

`<textarea>` permite escribir textos largos. Los atributos `rows` y `cols` determinan su tamaño inicial.

```html
<label for="comentarios">Comentarios:</label>
<textarea id="comentarios" name="comentarios"
          rows="5" cols="40"
          placeholder="Escribe aquí tu mensaje"></textarea>
```

## Lista desplegable

La etiqueta `<select>` crea una lista desplegable. Cada opción se define con `<option>`.

```html
<label for="provincia">Provincia:</label>
<select id="provincia" name="provincia">
    <option value="">Selecciona una provincia</option>
    <option value="coruna">A Coruña</option>
    <option value="lugo">Lugo</option>
    <option value="ourense">Ourense</option>
    <option value="pontevedra">Pontevedra</option>
</select>
```

También se puede crear una selección múltiple mediante `multiple`:

```html
<label for="idiomas">Idiomas conocidos:</label>
<select id="idiomas" name="idiomas" multiple>
    <option value="ingles">Inglés</option>
    <option value="frances">Francés</option>
    <option value="alemán">Alemán</option>
</select>
```

## Agrupar campos

`<fieldset>` agrupa campos relacionados y `<legend>` coloca el título del grupo.

```html
<form>
    <fieldset>
        <legend>Datos personales</legend>

        <label for="nombre2">Nombre:</label>
        <input type="text" id="nombre2" name="nombre">

        <label for="fecha">Fecha de nacimiento:</label>
        <input type="date" id="fecha" name="nacimiento">
    </fieldset>
</form>
```

## Validación de datos

Algunos atributos permiten controlar los datos antes de enviarlos:

- `required`: el campo debe estar relleno.
- `minlength` y `maxlength`: límites de longitud del texto.
- `min` y `max`: límites de valores numéricos o fechas.
- `pattern`: expresión regular que debe cumplir el valor.
- `checked`: deja una casilla o botón marcado inicialmente.
- `disabled`: desactiva un campo.

```html
<label for="telefono">Teléfono:</label>
<input type="tel" id="telefono" name="telefono"
       pattern="[0-9]{9}" maxlength="9" required>
```

En este ejemplo, el teléfono debe tener exactamente nueve cifras.

## Ejemplo completo: formulario de inscripción

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Formulario de inscripción</title>
</head>
<body>

    <h1>Inscripción al curso</h1>

    <form action="inscripcion.php" method="post">
        <fieldset>
            <legend>Datos personales</legend>

            <label for="nombre">Nombre:</label>
            <input type="text" id="nombre" name="nombre"
                   minlength="2" maxlength="50" required>
            <br><br>

            <label for="correo">Correo electrónico:</label>
            <input type="email" id="correo" name="correo" required>
            <br><br>

            <label for="nacimiento">Fecha de nacimiento:</label>
            <input type="date" id="nacimiento" name="nacimiento" required>
        </fieldset>

        <br>

        <fieldset>
            <legend>Preferencias del curso</legend>

            <p>Modalidad:</p>
            <input type="radio" id="presencial" name="modalidad"
                   value="presencial" checked>
            <label for="presencial">Presencial</label>

            <input type="radio" id="online" name="modalidad" value="online">
            <label for="online">Online</label>

            <p>Temas de interés:</p>
            <input type="checkbox" id="html" name="temas" value="html">
            <label for="html">HTML</label>

            <input type="checkbox" id="css" name="temas" value="css">
            <label for="css">CSS</label>

            <br><br>

            <label for="nivel">Nivel previo:</label>
            <select id="nivel" name="nivel">
                <option value="principiante">Principiante</option>
                <option value="intermedio">Intermedio</option>
                <option value="avanzado">Avanzado</option>
            </select>

            <br><br>

            <label for="comentarios">Comentarios:</label>
            <br>
            <textarea id="comentarios" name="comentarios"
                      rows="4" cols="40"></textarea>
        </fieldset>

        <br>
        <input type="submit" value="Inscribirse">
        <input type="reset" value="Limpiar formulario">
    </form>

</body>
</html>
```

## Actividades

1. Crea un formulario que solicite nombre, apellidos y edad.
2. Añade un campo de correo electrónico y uno de contraseña.
3. Incluye una lista desplegable con tres cursos diferentes.
4. Añade botones de radio para indicar si el alumno estudia por la mañana, la tarde o la noche.
5. Usa casillas de verificación para seleccionar los lenguajes que conoce.
6. Añade un área de texto para comentarios y los botones de enviar y borrar.

