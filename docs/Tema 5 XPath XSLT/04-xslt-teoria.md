# XSLT Teoría

[Tutorial de Eniun de XSLT](https://www.eniun.com/tutorial-xslt/).

De este tutorial, solo vamos a ver el elemento **`6.1. Elemento <xsl:value-of>`** y ninguno otro.

## Ejercicios para practicar

* [Biblioteca XSLT](biblioteca-xslt.zip).
* [Cuartel de héroes XSLT](cuartel-heroes-xslt.zip).

Descomprímelo y abre la carpeta descomprimida con Visual Studio Code.

## Esquema de cómo funciona `<xsl:template>`

El esquema de cómo funciona xslt utilizando la función `<xslt:template>` lo tienes para descargártelo aquí.

# Esquema de cómo funciona xslt

```mermaid
flowchart TD
    Inicio([Recorrer el XML nodo a nodo]) --> Coincide{¿El nodo N coincide<br/>con algún xsl:template?}
    
    %% Rama NO coincide
    Coincide -- No --> TieneContenido{¿N tiene contenido<br/>de texto?}
    TieneContenido -- Sí --> ImprimeN[Se imprime el contenido de N]
    TieneContenido -- No --> SiguienteNodo
    ImprimeN --> SiguienteNodo([Siguiente nodo])
    
    %% Rama SÍ coincide
    Coincide -- Sí --> Transforma["Se ejecuta la transformación del xsl:template<br/>(si hay xsl:value-of, se pone el contenido de N)"]
    Transforma --> Apply{¿Hay<br/>xsl:apply-templates?}
    
    Apply -- Sí --> SiguienteNodo
    Apply -- No --> Saltar[Saltar el nodo N completo y sus hijos]
    Saltar --> SiguienteNodo
    
    SiguienteNodo --> Inicio
```

## Diferentes salidas para `<xsl:stylesheet>`

Texto plano

```xml
<xsl:output method="text" encoding="UTF-8"/>
```

HTML

```xml
<xsl:output method="html" encoding="UTF-8" indent="yes"/>
```

XML

```xml
<xsl:output method="xml" encoding="UTF-8" indent="yes"/>
```

