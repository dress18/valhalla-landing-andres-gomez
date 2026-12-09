# Valhalla — Landing page de auditoría de software

Landing page responsive para Valhalla, un servicio de auditoría y calidad de software. El sitio presenta sus servicios, responde preguntas frecuentes, muestra testimonios y comunica sus planes.

**Sitio publicado:** [dress18.github.io/valhalla-landing-andres-gomez](https://dress18.github.io/valhalla-landing-andres-gomez/)

## Datos de la entrega

| Campo | Detalle |
| :--- | :--- |
| **Proyecto** | Valhalla Landing Page |
| **Autor** | Andrés Felipe Gómez Jiménez |
| **Clan** | Turing |
| **Cohorte** | Cohorte 8 (DL_MEDC8+) |
| **Repositorio** | [Abrir repositorio en github](https://github.com/dress18/valhalla-landing-andres-gomez) |
| **Demo** | [Abrir sitio en GitHub Pages](https://dress18.github.io/valhalla-landing-andres-gomez/) |

## Secciones

- **Inicio:** navegación y formulario de suscripción.
- **Nosotros:** presentación del servicio e imagen de una persona programando.
- **Cómo funciona:** servicios de publicación, analítica y acompañamiento.
- **Preguntas frecuentes:** respuestas desplegables y formulario de boletín.
- **Testimonios:** carrusel manual controlado con radios y CSS, sin JavaScript de interacción.
- **Precios:** tarjetas para los planes Básico, Pro y Empresa.
- **Footer:** navegación secundaria y enlace para volver al inicio.

## Capturas

Las capturas de escritorio y móvil están en `assets/img/`.

<details>
  <summary>Ver capturas de escritorio</summary>
  <p>
    <a href="assets/img/desktop-1.png"><img src="assets/img/desktop-1.png" alt="Captura de escritorio 1" width="360"></a>
    <a href="assets/img/desktop-2.png"><img src="assets/img/desktop-2.png" alt="Captura de escritorio 2" width="360"></a>
    <a href="assets/img/desktop-3.png"><img src="assets/img/desktop-3.png" alt="Captura de escritorio 3" width="360"></a>
    <a href="assets/img/desktop-4.png"><img src="assets/img/desktop-4.png" alt="Captura de escritorio 4" width="360"></a>
    <a href="assets/img/desktop-5.png"><img src="assets/img/desktop-5.png" alt="Captura de escritorio 5" width="360"></a>
  </p>
</details>

<details>
  <summary>Ver capturas de móvil</summary>
  <p>
    <a href="assets/img/mobile-1.png"><img src="assets/img/mobile-1.png" alt="Captura móvil 1" width="100"></a>
    <a href="assets/img/mobile-2.png"><img src="assets/img/mobile-2.png" alt="Captura móvil 2" width="100"></a>
    <a href="assets/img/mobile-3.png"><img src="assets/img/mobile-3.png" alt="Captura móvil 3" width="100"></a>
    <a href="assets/img/mobile-4.png"><img src="assets/img/mobile-4.png" alt="Captura móvil 4" width="100"></a>
    <a href="assets/img/mobile-5.png"><img src="assets/img/mobile-5.png" alt="Captura móvil 5" width="100"></a>
    <a href="assets/img/mobile-6.png"><img src="assets/img/mobile-6.png" alt="Captura móvil 6" width="100"></a>
    <a href="assets/img/mobile-7.png"><img src="assets/img/mobile-7.png" alt="Captura móvil 7" width="100"></a>
  </p>
</details>

## Validación HTML

La captura del Nu Html Checker registra la comprobación del sitio publicado con **cero errores y cero advertencias**.

<a href="assets/img/validador-w3c.png">
  <img src="assets/img/validador-w3c.png" alt="Resultado del Nu Html Checker: no hay errores ni advertencias" width="800">
</a>

## Retos resueltos

1. Organizar las secciones para que funcionen en móvil y escritorio sin perder legibilidad ni jerarquía visual.
2. Crear controles de navegación accesibles para el carrusel de testimonios sin agregar JavaScript.
3. Limitar Tailwind a la sección de precios para evitar que sus estilos globales interfieran con el CSS del resto de la página.

## Uso de asistencia de IA

Se utilizó IA como apoyo para estructurar y revisar HTML semántico, resolver detalles de diseño responsive y desarrollar interacciones CSS-only. Los cambios se integraron y revisaron en los archivos del proyecto. Los prompts documentados están en [`PROMPTS.md`](./PROMPTS.md).
