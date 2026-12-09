## Creación del CSS

**Prompt:** Ya tengo la estructura HTML semántica de Valhalla. Ayúdame a construir css/styles.css por secciones, tomando como referencia el anexo de la prueba. Empieza por el fondo oscuro, el acento lima y la fuente Inter. Después explica cómo dar estilo al menú, el hero, los formularios, Nosotros, Servicios, Preguntas, Testimonios y el pie de página. Trabaja primero para móvil y luego adapta el diseño a escritorio con Flexbox y Grid. Reutiliza los estilos que comparten los dos formularios, conserva el foco visible y no agregues JavaScript ni uses Tailwind fuera de Precios. Dame los cambios por bloques e indica qué comprobar en el navegador después de cada uno.

**Respuesta:** Primero definimos los colores en :root y aplicamos el fondo y la tipografía general. Después usamos Flexbox para el menú y Grid para acomodar la imagen de Nosotros y el boletín en escritorio, manteniendo una columna en móvil. Reutilizamos .signup-form para darles el mismo estilo a los dos formularios y .section-label para las etiquetas pequeñas. En Testimonios, usamos desplazamiento horizontal y enlaces a cada tarjeta, sin JavaScript. Al final, la página se revisó a 375 px en móvil y 1440 px en escritorio para tomar las capturas.

## Revisión de la arquitectura HTML

**Prompt:** Revisa la estructura de mi index.html para comprobar que se entienda y sea fácil de mantener. Fíjate en cómo se organizan header, main y footer, cómo se conectan los enlaces del menú con cada sección y cómo se relacionan las etiquetas con los campos de los formularios. Revisa también el orden de los títulos y la forma de presentar las citas y sus autores. Sugiere solo los ajustes necesarios, sin rehacer la página ni agregar div o JavaScript.

**Respuesta:** La revisión ayudó a ordenar el contenido dentro de body y a mantener una jerarquía clara: un título principal y un encabezado para cada sección. También se comprobó que los enlaces del menú apuntaran a sus secciones y que cada formulario tuviera su campo de correo bien identificado.

## Incorporación de los SVG

**Prompt:** Recomiéndame tres íconos de Lucide para Publicación, Analítica y Acompañamiento. Los necesito como archivos SVG locales, sin instalar paquetes ni usar JavaScript.

**Respuesta:** La IA sugirió una flecha de subida para Publicación, un gráfico de barras para Analítica y unos audífonos para Acompañamiento. Con esas referencias, creé los tres archivos SVG en assets/icons/.

## Qué conservé o cambié y por qué

- **CSS:** Conservé un solo archivo CSS y reutilicé la clase signup-form en los dos formularios para no repetir estilos. Ajusté la etiqueta «Cómo funciona» porque quedaba más alta de lo necesario.
- **HTML:** Conservé la estructura con header, main, footer y en Testimonios separé la cita del nombre de quien la dijo.
- **SVG:** Conservé los tres íconos sugeridos y creé los archivos de forma local. No usé los círculos de fondo: dejé los íconos junto al texto para mantener esa sección más sencilla.

## Reflexión

La primera sugerencia para la etiqueta ¿Cómo funciona? quedó incompleta. width: fit-content ajustaba el ancho, pero no evitaba que Grid estirara la etiqueta en altura. Lo detecté al ver la página en el navegador: el fondo se extendía mucho por debajo del texto. Añadí align-self: start para corregirlo. Eso me mostró que probar el resultado en pantalla importa tanto como revisar que el CSS esté bien escrito.