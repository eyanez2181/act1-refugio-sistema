
# Guía de uso del UI Kit

## Sistema de Control de Rescate y Adopción Animal

**Autora:** Evelyn Yadira Yanez Pineida

**Universidad:** Universidad Técnica de Manabí

**Asignatura:** Desarrollo de Sistemas Informáticos

**Versión:** 1.0

## 1. Introducción

El UI Kit es una biblioteca de componentes visuales
reutilizables desarrollada mediante HTML5 y CSS3 puro.

Su finalidad es establecer una identidad visual uniforme
para las interfaces del sistema de rescate animal.

## 2. Archivos principales

- index.html: demostración de los componentes visuales.
- style.css: variables, estilos y componentes reutilizables.
- GUIA-UI-KIT.md: documentación básica de uso.

## 3. Paleta de colores

| Color | Código hexadecimal |
|---|---|
| Primario | #166534 |
| Secundario | #475569 |
| Éxito | #15803D |
| Error | #B91C1C |
| Advertencia | #A16207 |
| Fondo | #F0FDF4 |
| Texto | #1F2937 |

La tipografía principal es Arial, sans-serif.

## 4. Vinculación de la hoja de estilos

Para utilizar los componentes en una página HTML,
se debe agregar dentro de la etiqueta head:

```html
<link rel="stylesheet" href="style.css">
```

## 5. Botones

Los botones utilizan una clase base denominada btn
y una clase adicional según el tipo de acción.

```html
<button class="btn btn-primario">Registrar</button>

<button class="btn btn-secundario">Consultar</button>

<button class="btn btn-peligro">Eliminar</button>
```

Incluyen estados de interacción hover y focus.

## 6. Formularios

Los campos utilizan la clase campo-formulario.

```html
<div class="grupo-formulario">
    <label for="nombre">Nombre del animal</label>
    <input type="text" id="nombre"
           class="campo-formulario">
</div>
```

La misma clase puede utilizarse en input, select
y textarea.

## 7. Tarjetas

Las tarjetas permiten presentar información
de los animales rescatados.

```html
<article class="card">
    <div class="card-encabezado">
        <h3>Max</h3>
    </div>
    <div class="card-contenido">
        <p>Categoría: Perro</p>
    </div>
</article>
```

Para organizar varias tarjetas se utiliza
la clase contenedor-tarjetas.

## 8. Etiquetas de urgencia

```html
<span class="badge badge-alta">Alta</span>

<span class="badge badge-media">Media</span>

<span class="badge badge-baja">Baja</span>
```

Los estados de atención disponibles son:

- badge-rescatado
- badge-tratamiento
- badge-adopcion
- badge-cerrado

## 9. Diseño responsive

El diseño utiliza CSS Grid, Flexbox y media queries.

En pantallas de hasta 600 píxeles, los botones,
las tarjetas y el menú se organizan verticalmente.

## 10. Accesibilidad

- Etiquetas asociadas a los campos del formulario.
- Indicadores visuales de enfoque.
- Textos descriptivos en las etiquetas de urgencia.
- Colores diferenciados y tipografía legible.
- Compatibilidad con la preferencia de movimiento reducido.

## 11. Tecnologías utilizadas

- HTML5.
- CSS3 puro.
- Visual Studio Code.
- Git.
- GitHub.

No se utilizan frameworks CSS ni librerías externas.

## 12. Alcance

La biblioteca constituye la base visual del sistema.
Los datos presentados son ejemplos demostrativos.
No incluye almacenamiento de datos ni lógica de negocio.
