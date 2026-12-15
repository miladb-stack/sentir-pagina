# Qué llevar al sitio real (sentir.pe)

Esta copia en GitHub Pages está configurada para servirse en el dominio **sentir.pe** (archivo `CNAME`): ya no tiene `noindex`
(solo `/clasica/` y `/moderno/` lo conservan), su `canonical` apunta a sentir.pe y hay `robots.txt` y `sitemap.xml`.
Mientras el DNS siga apuntando al WordPress original, nada de esto cambia el SEO de sentir.pe. Lista de lo que vale la pena llevar.

## 1. Meta descriptions (faltan en casi todas las páginas interiores)

En el sitio original solo la home y `/talleres/` tienen meta description; las demás páginas que revisé no. En Yoast:
editar cada página → "Meta description". Escritas solo con lo que cada página ya dice; la columna es la longitud en
caracteres. Para `/talleres/` la copia conserva la que ya tenía; el texto de la tabla es una alternativa.

| Página | Largo | Meta description |
|---|---|---|
| `/terapias/` | 143 | Psicoterapia individual, manejo de ansiedad, depresión, ataques de pánico, evaluaciones psicológicas y consejería para padres en Sentir, Surco. |
| `/talleres/` | 151 | Talleres grupales para conversar sobre temas personales, con personas que no conoces o con grupos de interés, en Sentir Consultorio Psicológico, Surco. |
| `/talleresdeveranoparaadolescentes/` | 147 | Verano 2027 en Surco: talleres de Habilidades Sociales (mar y jue) y Orientación Vocacional (mié y vie) para adolescentes de 12 a 16 años. 6 sesiones. |
| `/nosotros/` | 149 | Conoce al equipo de Sentir: psicólogos clínicos y psicoterapeutas psicoanalíticos colegiados, graduados del CPPL, en Los Álamos de Monterrico, Surco. |
| `/contacto/` | 145 | Contacta a Sentir Consultorio Psicológico en Los Álamos de Monterrico, Surco. Escríbenos por el formulario o por WhatsApp para coordinar tu cita. |
| `/blog/` | 92 | Artículos de Sentir Consultorio Psicológico sobre terapia psicológica, ansiedad y depresión. |
| `/terapia-para-ninos/` | 139 | Psicoterapia para niños desde los 3 años con enfoque psicoanalítico, usando el juego y el dibujo, en Sentir Consultorio Psicológico, Surco. |
| `/terapia-para-adolescentes/` | 137 | Psicoterapia individual para adolescentes con enfoque psicoanalítico y profesionales especializados, en un espacio confidencial en Surco. |
| `/terapia-para-adultos/` | 141 | Psicoterapia individual para adultos con enfoque psicoanalítico, presencial en Surco o virtual, con psicólogos colegiados graduados del CPPL. |
| `/terapia-para-pareja-y-familia/` | 143 | Terapia de pareja y familia con enfoque psicoanalítico vincular en Sentir, Surco: trabajamos los vínculos en profundidad, presencial o virtual. |
| `/evaluacion-y-diagnostico-psicologico/` | 147 | Evaluaciones psicológicas integrales para niños, adolescentes y adultos que identifican síntomas y orientan la terapia más adecuada. Sentir, Surco. |
| `/psicoterapia-individual-para-ninos-adolescentes-y-adultos/` | 155 | Psicoterapia individual para niños, adolescentes y adultos que promueve el autoconocimiento y el crecimiento personal, con guía profesional. Sentir, Surco. |
| `/en-que-consiste-la-terapia-psicologica/` | 130 | Qué es la terapia psicológica: estrategias y herramientas para afrontar problemas y controlar las emociones y los comportamientos. |
| `/beneficios-que-aporta-la-terapia-psicologica/` | 132 | Beneficios de la terapia psicológica: sentirte mejor, manejar conflictos, cambiar creencias limitantes y mejorar tu forma de pensar. |
| `/la-pandemia-provoca-un-aumento-de-la-ansiedad-y-la-depresion/` | 129 | Cómo los temores de la pandemia están aumentando los síntomas de ansiedad y depresión y por qué muchas personas no los reconocen. |
| `/la-covid-19-provoca-depresion-grave-mas-en-la-mitad-52-4-de-los-pacientes-que-superan-la-enfermedad/` | 145 | Estudio publicado en JAMA sobre la depresión grave tras superar la COVID-19: quiénes la presentan con más frecuencia y qué síntomas la acompañan. |

## 2. Home clásica (ahora en `/clasica/`)

Es la home de WordPress/Elementor con las mejoras aplicadas. La página principal de esta copia es ahora el rediseño (sección 5).

- **Título:** `Psicólogo en Surco, Monterrico | Terapia presencial y virtual | Sentir` (hoy es un eslogan).
- **H1:** `Atención psicológica en Surco` (hoy "Atención Psicológica").
- **Typo:** "Psicopterapia" → "Psicoterapia" en un título de servicio.
- Secciones nuevas: "Cómo empezar en Sentir" (4 pasos) y "Preguntas frecuentes" (6). Están en `clasica/index.html`, con el CSS en `assets/sentir-extra.css`.
- Datos estructurados `LocalBusiness` y `FAQPage` (bloque `<script type="application/ld+json" id="sentir-ld">`).
  Google limita hoy los resultados enriquecidos de FAQ a sitios de gobierno y salud muy conocidos, así que no esperar que aparezcan; el `LocalBusiness` sí es útil.

## 3. Diseño y accesibilidad

- Teal de la marca como **texto**: `#007a77` en vez de `#00cdc9` (de 1.9:1 a 5.2:1 de contraste sobre blanco). Fondos y bordes siguen igual.
- H1 de la home en Poppins (hoy Times New Roman de reemplazo en Elementor).
- Foco visible con teclado, `prefers-reduced-motion`, botón "volver arriba" con nombre accesible, alt en las fotos del equipo.

### 3.1 Ortografía y textos sin traducir (hay que corregirlos en WordPress)

Revisión con diccionario de español sobre las 23 páginas (el texto lo heredó el sitio original; la copia ya está corregida).

| Dónde | Dice | Debe decir |
|---|---|---|
| Barra gris superior y pie, todas las páginas | Los Alamos de Monterrico | Los **Á**lamos de Monterrico |
| Pie de las entradas del blog | Siguenos | **Sí**guenos |
| Blog y categoría "Articulos" | Articulos | **Artí**culos |
| Blog (listado de entradas) | Leer mas » | Leer **m**ás » |
| `/privacy-policy/` | Politicas de Privacidad · reservacion · título "Privacy Policy" | **Polí**ticas de Privacidad · reserva**ción** · "Política de privacidad" |
| `/talleres/` (título SEO) | Talleres Psicologicos \| Sentir Consultorio Psicologico | Talleres **Psicológicos** \| Sentir Consultorio **Psicológico** |
| `/nosotros/` (bio de Karime Mahamud) | Psicoanalitica · Psicoanalisis | Psicoanal**í**tica · Psicoan**á**lisis |
| `/talleresdeveranoparaadolescentes/` | Reconocimento | Reconoci**mi**ento |

Textos que siguen en inglés porque el tema (Astra) y los plugins no están traducidos: "Skip to content", "Menu",
"Post navigation", "Previous / Next Entrada", "Leave a Comment", "Cancel Reply", "Type here..", "Name* / Email* / Website",
"Search", "Read More »", "Website by Index.pe". Probablemente se resuelven poniendo el sitio en Español (Ajustes → Generales → Idioma)
y actualizando traducciones, o con un plugin como Loco Translate.

Además, al compartir en redes, las páginas sin meta description muestran un texto automático con saltos de línea pegados
("viernesHorario") y URLs de videos. Se arregla con la sección 1.

## 4. `llms.txt`

Borrador en `llms.txt`. No es un factor de ranking; si se quiere, activarlo desde Yoast o subirlo a la raíz de sentir.pe.

## 5. Rediseño (página principal de esta copia)

Es `index.html` en la raíz, con `assets/moderno.css` y `assets/moderno.js`. La home anterior quedó en `/clasica/` y
`/moderno/` redirige a la raíz. Página moderna con el contenido real del sitio (HTML + CSS + 20 líneas de JS, sin librerías ni WordPress).
Marca conservada (teal, verde, logo), claro y oscuro automáticos, accesible (contraste AA medido en ambos temas).
Quedó fuera a propósito la foto de los talleres de verano (`unnamed-1.jpg`): es una imagen generada con IA, con marca de
agua de Gemini y textos sin sentido ("PIENXA & GRANGE"). Conviene reemplazarla también en el sitio actual.

### 5.1 Páginas interiores rediseñadas (20)

Servicios (niños, adolescentes, adultos, pareja y familia, evaluación, psicoterapia individual, terapias, talleres, talleres de verano),
Nosotros, Contacto, Política de privacidad, Blog, 3 categorías y los 4 artículos. Mismo encabezado, pie, colores y tipografía que la principal.
Se generaron desde el texto real del sitio (una comprobación frase por frase no encontró contenido perdido). La versión anterior de estas páginas está
en el historial de git (commit `4207697`).

Cambios de contenido que conviene revisar:

- **Formularios y comentarios:** se quitaron el formulario de contacto y los comentarios de los artículos, porque necesitan WordPress; en su lugar hay botones de WhatsApp.
- **Teléfono:** en las respuestas "¿Cómo agendo una cita?" se quitó el número +51 936 017 724 (el botón de WhatsApp usa el +51 957 100 237) para no mostrar dos números distintos.
- **Talleres:** el original decía "promovemos dos tipos de talleres" pero lista tres; quedó como "distintos tipos".
- **Imágenes:** no se usan `unnamed.jpg` ni `unnamed-1.jpg` (generadas con IA, con marca de agua de Gemini y carteles sin sentido) ni `servicios*.jpg` (collages de fotos de stock). Se usan solo fotos reales del consultorio.
- **Gráfico de Statista** (artículo de la pandemia): está en inglés y con datos de EE. UU.; se agregó su fuente y una descripción en español.
- **Videos:** los 5 videos verticales de las psicólogas se mantienen, con reproductor y sin autoplay.

## 6. Pendientes de contenido (no los resolví)

- "Pía Zapata": se unificó la grafía con tilde (taller de verano, Nosotros y portada), como figura en la ficha del chatbot.

- Hay **dos números de WhatsApp**: +51 957 100 237 (botón "Agenda tu cita") y +51 936 017 724 (pie y FAQ de las páginas de servicio). Decidir cuál es el oficial.
- Talleres de verano 2027: Habilidades Sociales (martes y jueves, 12 a 28 de enero, S/ 490) y Orientación Vocacional (miércoles y viernes, 13 a 29 de enero, precio por confirmar); 6 sesiones cada uno, 12 a 16 años. La página incluye datos estructurados `Event`. Pendiente confirmar precio de Orientación Vocacional, cupos por turno y proceso de inscripción; después de enero hay que retirar o actualizar la página.
- El pie dice "Copyright © 2021" y los 4 artículos del blog son de 2021.
- **Medición (Google Ads / GA4):** las 21 páginas nuevas cargan solo el contenedor de Tag Manager `GTM-T3HGC3J` (el que tiene las conversiones de Google Ads y el Google tag de GA4 `G-4GBJHFHQTM`). No se agregó `AW-816825686` ni `gtag` aparte, para no contar doble. `GTM-MMN2J24H` está vacío y no se usa. `clasica/` conserva además el Facebook Pixel y Universal Analytics (ya sin uso).
- **Conversión "Whatsapp" de Google Ads:** en `GTM-T3HGC3J` se dispara con el evento `JoinChat` o con enlaces de texto "Citas Por WhatsApp" (sitio anterior). Los botones nuevos tienen otro texto, así que `assets/moderno.js` envía `JoinChat` al `dataLayer` en cada clic a WhatsApp. Más limpio a futuro: en GTM cambiar el disparador a "clic en URL que contiene `api.whatsapp`" y quitar ese bloque del JS.
- **Meta Pixel** (`875119482922148`): las 21 páginas nuevas lo cargan con `PageView`, y `assets/moderno.js` envía el evento personalizado `JoinChat` en cada clic a WhatsApp (mismo nombre que enviaba el widget del sitio anterior, para conservar el historial). La campaña activa de Meta es de mensajes y no depende del Pixel; el Administrador de eventos marca restricciones de uso compartido de datos por la categoría de salud.
