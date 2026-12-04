# Eclipsarium — Documentación del Proyecto (README)

Portal web divulgativo dedicado a la observación, comprensión científica y documentación fotográfica de eclipses solares y lunares. Desarrollado con **HTML5 semántico** y **CSS3 puro** (sin estilos en línea).

---

## 1. Adaptación a Dispositivos Móviles

### 1.1. Investigación realizada
Para lograr que el sitio web se visualice y utilice correctamente tanto en monitores de escritorio como en tablets y teléfonos móviles, se investigaron los siguientes fundamentos del diseño web adaptable:

* **Configuración de la ventana gráfica (`viewport`):** El uso de `<meta name="viewport" content="width=device-width, initial-scale=1.0">` en la cabecera `<head>` de todos los documentos HTML es indispensable para indicar al navegador móvil que ajuste el ancho de la página al ancho real de la pantalla del dispositivo, evitando que la web se muestre miniaturizada como en una pantalla de ordenador.
* **Consultas de medios (`@media` / *Media Queries*):** Funcionan como estructuras condicionales en CSS que permiten aplicar reglas específicas cuando la pantalla cumple determinadas dimensiones (por ejemplo, `@media (max-width: 950px)`, `@media (max-width: 768px)` y `@media (max-width: 600px)`).
* **Maquetación fluida con Flexbox y CSS Grid:** En lugar de utilizar tablas o anchos fijos en píxeles, el empleo de `display: flex` con `flex-wrap: wrap` y `display: grid` con `grid-template-columns: repeat(auto-fit, minmax(..., 1fr))` permite que los bloques y tarjetas se reorganicen automáticamente en menos columnas cuando se reduce el ancho disponible.
* **Unidades relativas e imágenes flexibles:** La combinación de porcentajes (`%`), unidades tipográficas relativas (`rem`) y reglas como `width: 100%; height: auto;` o `max-width: 100%` evita que las fotografías, vídeos o marcos incrustados (`<iframe>`) desborden el ancho del móvil y provoquen desplazamiento horizontal no deseado.
* **Desplazamiento controlado en tablas de datos:** En tablas informativas densas, envolver la tabla en un contenedor con `overflow-x: auto` permite deslizar la tabla horizontalmente en pantallas estrechas sin romper la estructura general de la página.

### 1.2. Cambios implementados en el proyecto
A partir de lo investigado, se aplicaron las siguientes modificaciones en las hojas de estilo del sitio:

* **Cabecera y pie de página (`estilos_encabezado_y_footer.css`):**
* **Tablets y pantallas medianas (`max-width: 950px`):** Se cambió `.header-eclipsarium` a disposición vertical (`flex-direction: column`) y altura automática (`height: auto`), permitiendo que los enlaces de navegación (`.nav-botones`) se distribuyan en varias líneas mediante `flex-wrap: wrap`. Se amplió el espaciador superior (`.espacio_blanco`) de `80px` a `115px` para evitar que la cabecera fija tape el inicio del contenido, se desactivó la expansión al pasar el cursor (`:hover`) en pantallas táctiles y se ajustó la animación `@keyframes descuelgue-header` para que la barra flotante ocupe el `94%` de ancho en lugar del `75%` de escritorio.
* **Móviles estrechos (`max-width: 600px`):** Se incrementó `.espacio_blanco` a `135px`, se redujo el tamaño del logotipo (`1.45rem`) y de los botones de navegación (`0.82rem`), y en el `footer` se compactó el espacio entre iconos sociales (`gap: 12px`) ampliando el bloque de contacto (`.footer-contacto`) al `90%` del ancho.
* **Portada (`index.html` — `css_index_styles.css`):**
* **Móviles y tablets (`max-width: 768px`):** Se redujeron los márgenes laterales de `.contenedor-principal`, se ajustó el `<iframe>` de cuenta regresiva con `max-width: 100%` y se forzó que `.columna-texto` y `.columna-imagen` ocupen el `100%` del ancho (`flex: 1 1 100%`) para apilarse en vertical. Asimismo, las cuadrículas `.rejilla-totalidad` y `.rejilla-recomendaciones` pasan a una única columna (`grid-template-columns: 1fr`).
* **Galería Multimedia (`multimedia.html` — `css_multimedia_styles_3.css`):**
* **Móviles y tablets (`max-width: 768px`):** Tanto la galería fotográfica (`.galeria-grid`) como los reproductores de vídeo (`.rejilla-videos`) se reorganizan en una sola columna (`1fr`). Se anuló la altura fija en las composiciones verticales (`.tarjeta-vertical img { height: auto; }`) para mantener su proporción sin recortes, se suavizó el efecto de ampliación al tocar (`.tarjeta-foto:hover` y `.tarjeta-video:hover` a `scale(1.02)`), se apiló en vertical el bloque del audio del Apolo 11 (`flex: 1 1 100%`) y se extendió el botón del formulario (`width: 100%`) para facilitar su uso táctil.
* **Próximos Eclipses (`nexteclipses.html` — `css_nexteclipses_styles.css`):**
* **Móviles y tablets (`max-width: 768px`):** Se apilaron en vertical las listas de eclipses solares y lunares (`.columna-eclipses { flex: 1 1 100%; }`) y se encapsuló la tabla de pronóstico meteorológico dentro de `.tabla-contenedor` con `overflow-x: auto`.
* **Sobre Nosotros y Contacto (`abtus.html` y `contactwus.html`):**
* **Móviles y tablets (`max-width: 768px`):** En `css_abtus_styles.css` se ajustó la altura de los retratos (`340px`) y el relleno de las tarjetas; en `css_contactwus_styles.css` se apilaron en una sola columna el formulario (`#formulario-contacto`) y el panel de preguntas frecuentes (`#seccion-faq`) mediante `flex: 1 1 100%`.

### 1.3. Fuentes consultadas
* **MDN Web Docs (Mozilla Developer Network):** Documentación sobre *Diseño web adaptable (Responsive Design)*, *Media Queries (`@media`)*, *Flexbox* y *CSS Grid Layout* ([developer.mozilla.org](https://developer.mozilla.org/es/)).
* **W3Schools:** Guías de referencia sobre la etiqueta `viewport`, consultas `@media` y tablas adaptables con `overflow-x` ([w3schools.com](https://www.w3schools.com/css/css_rwd_intro.asp)).
* **Recurso audiovisual de apoyo de la asignatura:** Tutorial en YT sobre publicación de la web en GitHub ([youtube.com/watch?v=8IdBAysF-U4](https://www.youtube.com/watch?v=8IdBAysF-U4)).

---

## 2. Derechos de Autor, Procedencia y Licencias de las Imágenes

Todas las fotografías astronómicas publicadas en la galería principal son **obras propias** capturadas y procesadas por uno de los autores del proyecto, y se distribuyen bajo la licencia del repositorio (**CC0 1.0 Universal — Dominio Público**), permitiendo su libre visualización y reutilización.

### 2.1. Galería de Eclipse Lunar — 28/08/2026 (`multimedia.html`)

| Archivo | Descripción | Procedencia / Autoría | Licencia |
| :--- | :--- | :--- | :--- |
| `Final4.jpg` | Montaje fotográfico de fases del eclipse lunar del 28/08/2026 | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `EclipseLuna3.jpg` | Fase parcial del eclipse lunar del 28/08/2026 | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `EclipseLuna12.jpg` | Detalle de la sombra terrestre sobre la superficie lunar | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Final2.jpg` | Secuencia vertical de la evolución del eclipse lunar | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Final1.jpg` | Composición vertical de la fase total («luna de sangre») | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Final3.jpg` | Montaje vertical completo del eclipse lunar del 28/08/2026 | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `EclipseLuna5.jpg` | Tonalidad cobriza durante la totalidad lunar | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `EclipseLuna8.jpg` | Fase avanzada del eclipse lunar del 28/08/2026 | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `EclipseLuna10.jpg` | Salida progresiva de la sombra terrestre (umbra) | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |

### 2.2. Galería de Eclipse Solar — 12/08/2026 (`multimedia.html`)

| Archivo | Descripción | Procedencia / Autoría | Licencia |
| :--- | :--- | :--- | :--- |
| `Avión-Final1.jpg` | Tránsito de un avión frente al disco solar eclipsado | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Eclipse10.jpg` | Inicio de la fase parcial del eclipse solar del 12/08/2026 | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Eclipse17.jpg` | Disco solar parcialmente ocultado por la Luna | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Final1.1.jpg` | Composición secuencial de fases del eclipse solar | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Eclipse26.jpg` | Instantes previos a la fase de totalidad solar | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Final2.1.jpg` | Secuencia cronológica completa del eclipse solar | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Eclipse29.jpg` | Corona solar visible durante la totalidad | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Totalidad-Final1.jpg` | Composición artística de la totalidad solar del 12/08/2026 | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |
| `Eclipse6.jpg` | Detalle de manchas solares durante el eclipse parcial | Fotografía propia — Alfonso Pajares | CC0 1.0 Universal (Obra propia) |

### 2.3. Otros recursos gráficos y multimedia del sitio

* **Retratos del equipo (`abtus.html`):** `foto_guille.jpg`, `foto_sito.jpg` y `foto_guille_y_sito.jpeg` son fotografías propias de los autores del sitio web (Guillermo Jiménez Ramírez y Alfonso Pajares López), publicadas bajo licencia **CC0 1.0 Universal**.
* **Esquemas explicativos (`index.html`):**
* `tipos-eclipse.jpg`: Procedencia **EcoAvant** (citado en el pie de imagen para uso educativo y divulgativo).
* `tipos-eclipses-solares.jpg`: Procedencia **CloudFront** (citado en el pie de imagen para uso educativo y divulgativo).
* `tipos-eclipse-luna.jpg`: Procedencia **Instituto Geográfico Nacional (IGN)** (material divulgativo oficial reutilizable citando la fuente).
* **Vídeos y audio histórico (`multimedia.html`):**
* `videoeclipseluna.mp4` y `videoeclipsesol.mp4`: Obtenidos de **Pexels** bajo **Licencia Pexels** (uso gratuito libre sin atribución obligatoria, aunque acreditada en el pie de vídeo).
* `Apollo11OnboardAudioHighlightClip1.mp3`: Grabación histórica de la misión Apolo 11 (NASA, 1969) obtenida de **Internet Archive (`archive.org`)**, en **Dominio Público**.
* **Textura de fondo e iconos (`varios/`):** `background.png` empleado como patrón libre en mosaico; `facebook_logo.png`, `x_logo.png` e `ig_logo.jpeg` utilizados exclusivamente como iconos identificativos de enlace a redes sociales.