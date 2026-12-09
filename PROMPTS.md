# Prompts utilizados

Este archivo documenta tres prompts usados como apoyo durante el desarrollo de la landing page.

## Prompt 1: estructura HTML5 semántica

- **Objetivo:** construir la estructura de `index.html` con las secciones de Valhalla, navegación por anclas y controles nativos, sin JavaScript propio para la interacción.
- **Prompt:**
  > Construye la estructura HTML5 semántica de `index.html` para la landing page de Valhalla usando las secciones oficiales, enlaces internos a anclas y `<details>`/`<summary>` sin JavaScript.
- **Técnica aplicada:** describir el resultado esperado y fijar restricciones explícitas de semántica y tecnología.
- **Resultado:** se organizó la página con `<header>`, `<nav>`, `<main>`, `<section>`, `<aside>`, `<blockquote>`, `<figure>` y elementos `<details>` para el menú móvil y las preguntas frecuentes.
- **Cambios integrados:** se mantuvo la estructura y el contenido solicitado; se diferenciaron los identificadores del FAQ y su título de boletín, y se agregó un destino superior para el enlace “Volver arriba”.

## Prompt 2: adaptar el carrusel de móvil a escritorio

- **Objetivo:** ajustar la presentación del carrusel de testimonios en pantallas de escritorio sin perder su funcionamiento mobile-first ni agregar JavaScript.
- **Prompt:**
  > Adapta los estilos del carrusel de testimonios de móvil a escritorio siguiendo las capturas de referencia. Mantén el enfoque mobile-first, los indicadores y la navegación manual sin JavaScript.
- **Técnica aplicada:** describir el cambio de breakpoint deseado y conservar las restricciones de interacción existentes.
- **Resultado:** el carrusel mantiene tarjetas anchas en móvil y muestra más tarjetas a la vez en escritorio; los indicadores siguen controlando el desplazamiento con CSS.
- **Cambios integrados:** se ajustaron el ancho de las tarjetas y la distancia de desplazamiento en escritorio, sin añadir JavaScript.

## Prompt 3: completar y dar formato al README

- **Objetivo:** completar la documentación del proyecto y presentar claramente sus datos, capturas, decisiones técnicas e instrucciones de ejecución.
- **Prompt:**
  > Completa y da formato al `README.md` con los datos del proyecto, las capturas de `assets/img/`, las decisiones técnicas, los pasos para ejecutarlo localmente y el resultado de la validación HTML.
- **Técnica aplicada:** enumerar las secciones que debe incluir la documentación e indicar dónde están los recursos existentes.
- **Resultado:** el README ahora incluye la descripción, los datos de entrega, las capturas de escritorio y móvil, la validación W3C y las instrucciones para ejecutar el sitio.
- **Cambios integrados:** se usaron las imágenes que ya estaban en `assets/img/` y se documentó que los formularios no están conectados a un servicio de suscripción.
