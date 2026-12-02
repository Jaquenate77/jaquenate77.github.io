# Documentación de Estilos CSS — Eclipsarium

Este proyecto utiliza una arquitectura modular en CSS3 puro (sin frameworks externos) para mantener una identidad visual coherente en todo el portal astronómico, separando por completo la estructura semántica HTML de la presentación visual.

## Sistema de Diseño Global

Todas las hojas de estilo comparten una misma base visual definida al inicio de cada archivo:

* **Variables CSS (":root"):** Centralizan la paleta cromática oficial de Eclipsarium. Cambiar un valor en ":root" actualiza automáticamente el componente en toda la página.
* **Tipografía personalizada ("@font-face"):** Carga la fuente local "Anta-Regular.ttf" con "font-display: swap" para evitar bloqueos visuales mientras se descarga la tipografía.
* **Fondo y efecto cristal:** El "body" aplica una textura estrellada en mosaico ("background-repeat: repeat") con desplazamiento fijo ("background-attachment: fixed"). Sobre ella, las tarjetas utilizan fondos semitransparentes.
* **Control de caja ("box-sizing: border-box"):** Aplicado mediante el selector universal "*" para que los rellenos ("padding") y bordes no sumen ancho extra ni descuadren los contenedores.

---

## Estructura de Archivos CSS

### 1. "estilos_encabezado_y_footer.css" (Componentes Comunes)
Gestiona los elementos compartidos por todas las páginas del sitio:
* **Barra de progreso de lectura (".scroll-progress"):** Línea dorada fija en el borde superior que crece de "0%" a "100%" al hacer scroll mediante "@supports (animation-timeline: scroll())".
* **Cabecera dinámica (".header-eclipsarium"):** Barra fija en la parte superior que se encoge al "75%" de ancho, redondea sus bordes y activa desenfoque de fondo al desplazarse hacia abajo ("@keyframes descuelgue-header").
* **Pie de página (".footer-eclipsarium"):** Incluye un destello dorado superior creado con el pseudoelemento "::before" (simulando el borde de un eclipse), botones redondeados para redes sociales con animación al pasar el cursor y datos de contacto.

### 2. "css_index_styles_3.css" (Portada — "index.html")
* **Cuenta regresiva (".seccion-contador"):** Centra y enmarca el "<iframe>" del temporizador hacia el próximo eclipse.
* **Bloques de contenido (".tarjeta-contenido"):** Maquetación con Flexbox ("flex-wrap: wrap") que empareja las explicaciones teóricas con sus esquemas gráficos, usando viñetas personalizadas ("✦") mediante "::before".
* **Anatomía de la totalidad y recomendaciones:** Utiliza CSS Grid ("repeat(auto-fit, minmax(320px, 1fr))") para organizar las 6 fases de la totalidad solar y las tarjetas de observación segura.

### 3. "css_multimedia_styles_3.css" (Galería — "multimedia.html")
* **Galería fotográfica (".galeria-grid"):** Cuadrícula adaptativa donde las imágenes conservan su proporción original ("width: 100%; height: auto") sin recortes. Al pasar el ratón, las tarjetas hacen zoom ("transform: scale(1.06)") y se elevan sobre las vecinas con "z-index: 10".
* **Vídeos y audio histórico:** Rejilla adaptable para los vídeos de eclipses (".rejilla-videos") y tarjeta flexible para la grabación del Apolo 11 (".tarjeta-audio") con iluminación sutil en el borde al pasar el cursor.
* **Formulario de astrofotografía (".tarjeta-formulario"):** Campos apilados con Flexbox, resaltado dorado al enfocar cada campo (":focus") y casillas de verificación personalizadas con "accent-color".

### 4. "css_nexteclipses_styles.css" (Próximos Eclipses — "nexteclipses.html")
* **Acordeones interactivos ("<details>" y "<summary>"):** Ocultan el marcador nativo del navegador y añaden una flecha dorada ("::after") que rota "180deg" cuando el bloque tiene el atributo "[open]".
* **Listas de eventos (".bloque-eclipses"):** Dos columnas paralelas con Flexbox para eclipses solares y lunares, con desplazamiento lateral ("translateX(4px)") al señalar cada fecha.
* **Tabla meteorológica (".tabla-contenedor"):** Envuelve la tabla en un contenedor con "overflow-x: auto" para permitir desplazamiento horizontal en pantallas estrechas e incluye etiquetas de probabilidad (".etiqueta.verde" y ".etiqueta.amarillo").

### 5. "css_abtus_styles.css" (Sobre Nosotros — "abtus.html")
* **Tarjetas del equipo (".card-miembro"):** Distribuye los perfiles de los fundadores mediante Flexbox y ajusta los retratos con "object-fit: cover" y "object-position: top" para evitar recortes en la parte superior.
* **Historia conjunta (".historia-conjunta"):** Bloque inferior flexible que combina fotografía grupal y relato del proyecto.

### 6. "css_contactwus_styles.css" (Contacto y FAQ — "contactwus.html")
* **Distribución en dos columnas (".layout-contacto"):** Coloca en paralelo el formulario de contacto ("#formulario-contacto") y el panel de preguntas frecuentes ("#seccion-faq") con "align-items: flex-start".
* **Preguntas frecuentes desplegables (".faq-item"):** Implementa indicadores visuales "+" y "−" mediante "summary::after" según el estado abierto o cerrado de cada pregunta.

---

## Diseño Adaptable (*Responsive Design*)

El proyecto incorpora consultas de medios ("@media") para garantizar una visualización correcta en cualquier dispositivo:
* **"max-width: 950px" y "600px" ("estilos_encabezado_y_footer.css"):** Apila el logotipo y los botones de navegación en columna, desactiva la expansión en ":hover" para pantallas táctiles y ajusta el ancho del menú flotante al "94%".
* **"max-width: 768px" (Hojas de cada página):** Fuerza que las columnas flexibles pasen a ocupar el "100%" del ancho ("flex: 1 1 100%"), convierte las cuadrículas Grid en una sola columna ("1fr") y reduce márgenes y tamaños tipográficos para móviles y tablets.
