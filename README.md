# Valhalla

Landing de un servicio de auditoría de software con HTML y CSS.

**Samuel Monsalve · Clan Tesla AM · Cohorte 8**

- Repositorio: https://github.com/SAMUCODEX/valhalla-landing-Samuel-Monsalve/
- Sitio publicado: https://samucodex.github.io/valhalla-landing-Samuel-Monsalve/

## Capturas

![Vista móvil a 375 px](assets/img/mobile-375.png)
![Vista de escritorio a 1440 px](assets/img/desktop-1440.png)
![Resultado del validador W3C](assets/img/w3c.png)

## Decisiones

- Usé details y summary para abrir las preguntas sin JavaScript.
- Usé Grid para poner la foto de «Nosotros» debajo del texto en móvil y al lado en pantallas grandes.
- Usé enlaces a cada tarjeta para navegar entre testimonios sin JavaScript.

## Reto y solución

La etiqueta ¿Cómo funciona? se estiraba hasta ocupar toda la altura de su fila. Lo corregí con align-self: start para que quedara arriba y su fondo se ajustara al texto, sin cambiar el HTML.

## Plus y uso de IA

Usé Tailwind CSS v3 por CDN solo en Precios. Desactivé Preflight para conservar los estilos del resto de la página.

Usé ChatGPT para revisar la estructura y recibir ejemplos puntuales de HTML, CSS y Tailwind. Adapté esos ejemplos al proyecto. Los prompts están en [PROMPTS.md](PROMPTS.md).
