# ✦ Constelación de Moles · Perfil de Polaridades

**Actividad interactiva — Semana 3 · Tipografía · UTP 2026-I**

Herramienta pedagógica de archivo único (HTML) que permite al estudiante realizar un análisis tipográfico completo mediante la Constelación de Atributos de Abraham Moles y el Diferencial Semántico de Osgood. Funciona como Progressive Web App (PWA): se instala en el dispositivo y opera sin conexión a internet.

---

## Descripción general

La actividad guía al estudiante a través de cuatro fases integradas de análisis tipográfico:

1. **Carga de imagen tipográfica** — El estudiante sube una captura de pantalla o fotografía de la tipografía a analizar en formato horizontal (16:9). Sobre esta imagen se superponen 9 hotspots arrastrables.

2. **Constelación de Moles (hotspots)** — Cada hotspot se posiciona sobre un atributo formal de la tipografía (asta, bowl, terminal, serif, contraste, etc.) y se etiqueta con un nombre, una descripción connotativa y un valor numérico (1–7).

3. **Perfil de Polaridades (Osgood)** — Un panel de 23 pares de adjetivos bipolares (Claro/Confuso, Elegante/Vulgar, Moderno/Tradicional, etc.) con sliders de escala 1–7. Un gráfico SVG en tiempo real dibuja la curva del perfil tipográfico y calcula automáticamente los tres ejes semánticos: Potencia, Actividad y Valoración.

4. **Cuestionario reflexivo** — Tres preguntas abiertas obligatorias (mín. 30 caracteres) que vinculan el análisis formal con la connotación semántica y proponen una modificación creativa justificada.

Al finalizar, el estudiante envía la actividad por correo electrónico (mailto) con copia automática al docente y al propio estudiante, o exporta un PDF completo mediante la función de impresión del navegador.

---

## Características técnicas

### Archivo único autocontenido
- **Cero dependencias externas** (salvo Google Fonts): todo el CSS, JS, SVG y manifest están embebidos en un solo archivo `.html`.
- No requiere servidor, framework ni build system. Se abre directamente desde el explorador de archivos.
- Iconos y manifest PWA embebidos en base64 / data URI.

### Interfaz interactiva
- **Hotspots arrastrables** (mouse y touch) con sistema de etiquetado modal.
- **Sliders de polaridad** con gradiente dinámico y actualización en tiempo real del gráfico SVG.
- **Gráfico SVG en vivo** que renderiza la polilínea del perfil tipográfico con 23 puntos sobre cuadrícula numerada.
- **Cálculo automático de ejes semánticos** (Potencia, Actividad, Valoración) con descriptor textual y promedio numérico.
- **Detección de polos dominantes** (valores ≤2 o ≥6) con indicadores visuales.

### Generación de PDF por impresión (`buildPrintSummary`)
Al pulsar el botón **PDF** se genera dinámicamente un bloque de resumen imprimible que contiene:

| Sección | Contenido incluido |
|---|---|
| Datos del estudiante | Nombre completo, correo electrónico (con estilo de enlace), código, sección/turno, tipografía analizada, timestamp de generación |
| Constelación de Moles | Tabla con todos los hotspots etiquetados: número, atributo, valor y descripción/connotación completa |
| Perfil de Polaridades | Tabla de 23 pares con barra visual de posición, valor numérico y ambos polos; resumen de ejes (Potencia, Actividad, Valoración) con promedios; polos dominantes |
| Cuestionario | Texto íntegro de las tres respuestas (P01, P02, P03) con preservación de saltos de línea (`white-space: pre-wrap`) |

Los controles interactivos (inputs, sliders, textareas) se ocultan en `@media print` y son reemplazados por el resumen de texto plano, garantizando que el PDF capture la totalidad de la información registrada.

### Progressive Web App (PWA)
- **Service Worker inline** (blob-based) con estrategia network-first y fallback a caché.
- Filtra correctamente peticiones no-GET, URIs `data:` y extensiones de navegador.
- Página offline HTML legible cuando no hay conexión ni caché disponible.
- Compatible con `https:` y `localhost` / `127.0.0.1` (para pruebas locales).
- Actualización automática del SW cada 30 minutos.
- Botón de instalación nativo (`beforeinstallprompt`) con feedback visual.
- Barra de estado offline con detección automática de conectividad.

---

## Estructura del documento

```
Tarea_index.html
│
├─ <head>
│   ├─ Meta tags (charset, viewport, theme-color, apple-mobile)
│   ├─ Manifest PWA (base64 inline)
│   ├─ Favicon SVG (data URI)
│   ├─ Google Fonts (Playfair Display, DM Mono, Barlow Condensed)
│   └─ <style> — CSS completo (~215 líneas)
│       ├─ Variables CSS (:root)
│       ├─ Layout y componentes
│       ├─ Estilos de impresión (.print-summary, @media print)
│       └─ PWA (install button, offline bar)
│
├─ <body>
│   ├─ Modal de edición de hotspot
│   ├─ Header con botones PDF / Instalar / etiqueta de curso
│   ├─ Barra offline
│   ├─ <form id="mainForm">
│   │   ├─ Bloque de datos del estudiante (5 campos)
│   │   ├─ Contenedor de resumen imprimible (#printSummary)
│   │   ├─ Sección de imagen + 9 hotspots
│   │   ├─ Sección de sliders (23 pares)
│   │   │   ├─ Columna izquierda: slider rows
│   │   │   └─ Columna derecha: ejes, gráfico SVG, polos
│   │   ├─ Cuestionario (3 preguntas)
│   │   └─ Botón de envío + nota de correo
│   └─ Footer institucional
│
└─ <script> — JavaScript (~400 líneas)
    ├─ PAIRS[] — 23 pares de polaridades
    ├─ onSlider() — actualización de valores y gradientes
    ├─ updateChart() — renderizado SVG del perfil
    ├─ updateAxisSummary() — cálculo de ejes semánticos
    ├─ Hotspot drag (mouse + touch)
    ├─ Modal CRUD (open, save, clear, close)
    ├─ loadImage() — carga de imagen con FileReader
    ├─ buildPrintSummary() — generación del resumen PDF
    ├─ printPDF() — invocación de window.print()
    ├─ submitForm() — validación y envío mailto
    ├─ Service Worker (registro, caché, fetch)
    ├─ Install prompt y appinstalled
    └─ Detección online/offline
```

---

## Uso

### Para el estudiante

1. **Abrir** el archivo `Tarea_index.html` en un navegador moderno (Chrome, Edge, Firefox, Safari).
2. **Completar** los datos personales: nombre, correo electrónico (obligatorios), código y sección.
3. **Cargar** una imagen tipográfica horizontal (16:9, mín. 1280×720 px).
4. **Arrastrar** los hotspots a los atributos formales de la tipografía.
5. **Etiquetar** cada hotspot haciendo clic: seleccionar atributo, escribir descripción connotativa, asignar valor 1–7.
6. **Ajustar** los 23 sliders del Perfil de Polaridades observando el gráfico en tiempo real.
7. **Responder** las tres preguntas del cuestionario (mín. 30 caracteres cada una).
8. **Enviar** la actividad por correo (botón "Enviar Actividad") o **exportar PDF** (botón "PDF" en el header).

### Para el docente

- El correo de entrega se envía automáticamente a `c12139@utp.edu.pe` con copia al estudiante.
- El PDF generado por impresión incluye todos los datos, hotspots, valores de polaridades y respuestas completas, listos para evaluación.
- La aplicación no requiere servidor; se puede distribuir como archivo adjunto, en Google Drive, o en cualquier LMS.

---

## Pares de polaridades (Diferencial Semántico)

| # | Polo izquierdo | Polo derecho |
|---|---|---|
| 1 | Claro | Confuso |
| 2 | Fácil | Difícil |
| 3 | Rico | Pobre |
| 4 | Lento | Rápido |
| 5 | Funcional | Decorativo |
| 6 | Joven | Viejo |
| 7 | Dinámico | Estático |
| 8 | Sobrio | Recargado |
| 9 | Ligero | Pesado |
| 10 | Elegante | Vulgar |
| 11 | Moderno | Tradicional |
| 12 | Simple | Complicado |
| 13 | Antiguo | Nuevo |
| 14 | Fuerte | Débil |
| 15 | Artificial | Natural |
| 16 | Clásico | Romántico |
| 17 | Grueso | Delgado |
| 18 | Específico | General |
| 19 | Placentero | Agobiante |
| 20 | Activo | Pasivo |
| 21 | Masculino | Femenino |
| 22 | Tímido | Valeroso |
| 23 | Discreto | Agresivo |

### Ejes semánticos (agrupación de Osgood)

- **Potencia** → ítems 4, 9, 14, 17, 22 (Rápido, Pesado, Fuerte, Grueso, Valeroso)
- **Actividad** → ítems 7, 20, 6, 4 (Dinámico, Activo, Joven, Rápido)
- **Valoración** → ítems 1, 10, 11, 12, 8, 19 (Claro, Elegante, Moderno, Simple, Sobrio, Placentero)

---

## Diseño visual

| Elemento | Valor |
|---|---|
| Fondo principal | `#050503` (negro cálido) |
| Superficie | `#0e0e0a` / `#161612` |
| Borde | `#26261d` |
| Acento / Gold | `#c9a227` |
| Texto primario | `#f2efe6` (crema) |
| Texto secundario | `#8a8270` |
| Hotspot activo | `#22d3ee` (cyan) |
| Error | `#d94040` |
| Éxito | `#2e7d52` |
| Tipografía display | Playfair Display (serif, 700/900) |
| Tipografía monoespaciada | DM Mono (300/400/500) |
| Tipografía UI | Barlow Condensed (300–800) |

---

## Requisitos

- Navegador moderno con soporte ES6+ (Chrome 80+, Firefox 78+, Safari 14+, Edge 80+).
- Para funcionalidad PWA completa: servir desde `https://` o `localhost`.
- Para envío por correo: cliente de correo configurado (mailto).
- Sin dependencias de servidor, base de datos ni npm.

---

## Marco teórico-pedagógico

La actividad integra dos marcos de análisis semiológico aplicados a la tipografía:

- **Constelación de Atributos de Abraham Moles** (1966) — Modelo de análisis que descompone un objeto de comunicación visual en una constelación de atributos formales, cada uno con un valor psicológico y connotativo que contribuye al significado global del signo.

- **Diferencial Semántico de Charles E. Osgood** (1957) — Técnica de medición de la significación connotativa mediante escalas bipolares de 7 puntos, organizada en tres dimensiones factoriales: Evaluación (Valoración), Potencia y Actividad (EPA).

El diseño pedagógico sigue el modelo **IUTPC** y los principios de **Diseño Universal para el Aprendizaje (DUA 3.0)** integrados con el **ciclo experiencial de Kolb**, dentro del marco de investigación doctoral del docente (modelo MPI-DUAE).

---

## Licencia y créditos

- **Docente**: Mg. Mario Rafael Quiroz Martínez
- **Curso**: Tipografía · Facultad de Ciencias de la Comunicación
- **Institución**: Universidad Tecnológica del Perú (UTP)
- **Período**: 2026-I · Semana 3
- **Marca**: d3magindesign

---

*Archivo único autocontenido · Sin dependencias · PWA offline-ready · PDF completo por impresión*
