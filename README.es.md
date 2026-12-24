<div align="center">

# TTOS Studio — Generador Automatizado de Voz Neural y Videos Full HD para Presentaciones

**Convertí guiones estructurados y presentaciones PowerPoint (`.pptx`) o PDF en videos narrados en Full HD (1080p) con múltiples voces sincronizadas — desde un estudio web interactivo o por línea de comandos.**

[🇬🇧 English](./README.md) | 🇪🇸 **Español**

[![Folleto ES](https://img.shields.io/badge/Folleto-Espa%C3%B1ol-198754?style=for-the-badge)](./docs/FOLLETO.es.md)
[![Brochure EN](https://img.shields.io/badge/Brochure-English-0B5ED7?style=for-the-badge)](./docs/BROCHURE.en.md)
[![Salida](https://img.shields.io/badge/Salida-MP4%201080p%20%2B%20MP3-7C3AED?style=for-the-badge)](#arquitectura-de-alto-nivel)
[![Showcase](https://img.shields.io/badge/Repo-Demo%20%2F%20Showcase-6366F1?style=for-the-badge)](#acerca-de-este-repositorio)

</div>

---

## Acerca de este repositorio

Este es un **repositorio público de demostración (showcase)** que presenta las capacidades, el flujo general y el folleto de **TTOS Studio**. El pipeline de síntesis, el backend web y el código fuente completo permanecen en un repositorio privado.

> ¿Buscás un resumen listo para compartir? Abrí el **[Folleto en Markdown](./docs/FOLLETO.es.md)** o el **[Folleto visual imprimible (HTML → PDF)](./docs/folleto-es.html)**.

---

## El problema

Producir videos de capacitación, clases grabadas o presentaciones narradas de manera manual consume demasiado tiempo:

- **Regrabaciones constantes:** corregir una frase o actualizar una diapositiva obliga a volver a grabar locuciones y reeditar la línea de tiempo.
- **Coordinación de múltiples voces:** armar diálogos con varios oradores exige coordinación de grabaciones y nivelación manual de audio.
- **Editores pesados:** sincronizar cada cambio de diapositiva con el audio consume horas en editores de video tradicionales.

## La solución

**TTOS Studio** automatiza de punta a punta la generación de videos narrados a partir de un guion en texto y una presentación `.pptx` o `.pdf`:

1. **Estudio Web Interactivo (`TTOS Studio`):** arrastrá el guion y la presentación, detectá automáticamente los oradores, asigná voces neurales con ajuste de velocidad/tono, escuchá una prueba al instante y renderizá con barra de progreso y reproductor integrado.
2. **Modo Consola (CLI):** automatización desatendida para generar videos MP4 o pistas MP3 consolidadas en flujos repetitivos.

---

## Funcionalidades destacadas

| Área | Lo más importante |
| :--- | :--- |
| **Voces neurales multi-orador** | Detecta automáticamente todos los personajes/oradores del guion y permite elegir entre más de 20 voces neurales con ajuste independiente de **velocidad** y **tono**. |
| **Prueba de audio en vivo** | Permite preescuchar cada voz antes de renderizar el video completo. |
| **Sincronización automática por diapositiva** | Renderiza diapositivas `.pptx` y `.pdf` en alta resolución y ajusta con precisión la duración de cada lámina a su narración. |
| **Control fino del ritmo** | Configurable la pausa entre oradores de una misma diapositiva y la transición entre diapositivas (incluso cambio inmediato sin espera). |
| **Síntesis de audio en paralelo** | Genera múltiples fragmentos de voz de forma concurrente para reducir drásticamente los tiempos de producción. |
| **Salida MP4 Full HD o solo MP3** | Exporta videos **MP4 1080p** listos para publicar (con reproductor integrado) o pistas de audio **MP3** consolidadas. |

---

## Arquitectura de alto nivel

TTOS Studio coordina la conversión de diapositivas, la síntesis paralela de voces neurales y el ensamblado audiovisual sincronizado en un flujo simple:

```mermaid
flowchart LR
    Inputs["Entradas<br/>Presentación (.pptx / .pdf)<br/>+ Guion estructurado (.txt)"]
    Studio["TTOS Studio<br/>(Interfaz Web o CLI)"]
    Slides["Conversor de Láminas<br/>(Imágenes HD)"]
    TTS["Motor de Voz Neural<br/>(Múltiples Oradores)"]
    Composer["Ensamblador Audiovisual<br/>(Sincronización Automática)"]
    Output["Resultado Final<br/>Video MP4 Full HD 1080p<br/>o Audio MP3"]

    Inputs --> Studio
    Studio --> Slides
    Studio --> TTS
    Slides --> Composer
    TTS --> Composer
    Composer --> Output
```

### Flujo de creación paso a paso

```mermaid
flowchart LR
    A["1. Carga de Archivos<br/>Presentación + Guion"] --> B["2. Ajuste de Voces<br/>Detección automática y prueba"]
    B --> C["3. Ritmo y Pausas<br/>Transiciones configurables"]
    C --> D["4. Render y Descarga<br/>Progreso en vivo + reproductor"]
```

### Panorama tecnológico (resumen)

- **Estudio Web:** Interfaz visual moderna con carga *drag-and-drop*, pruebas de voz en vivo, barra de progreso en tiempo real y reproductor integrado.
- **Pipeline multimedia:** Automatización en Python que integra síntesis de voz neural, renderizado desatendido de presentaciones y composición Full HD.
- **Uso dual:** Interfaz intuitiva para usuarios no técnicos y modo CLI para generación por lotes.

---

## Vista previa (Capturas de pantalla)

> *Nota: Se muestran marcadores temporales hasta agregar las capturas finales en [`assets/screenshots/`](./assets/screenshots/). Consultá la [guía de capturas](./assets/screenshots/README.md).*

| Carga de Guion y Presentación | Configuración de Voces por Orador |
| :---: | :---: |
| ![TTOS Carga de Archivos](assets/screenshots/01-studio-archivos.png) | ![TTOS Configuración de Voces](assets/screenshots/02-configuracion-voces.png) |
| *Selección arrastrar-y-soltar de `.txt` y `.pptx` / `.pdf`* | *Oradores detectados, voz neural, velocidad, tono y preescucha* |

| Sincronización y Renderizado en Vivo | Reproductor Integrado y Descarga Full HD |
| :---: | :---: |
| ![TTOS Renderizado](assets/screenshots/03-sincronizacion-render.png) | ![TTOS Reproductor Final](assets/screenshots/04-video-reproductor.png) |
| *Ajustes de pausas, barra de progreso y registro de avance* | *Reproducción inmediata y descarga directa del MP4 1080p* |

---

## Folleto comercial y material de presentación

- **Folleto en Markdown (lectura directa en GitHub):** [docs/FOLLETO.es.md](./docs/FOLLETO.es.md) | [docs/BROCHURE.en.md](./docs/BROCHURE.en.md)
- **Folleto imprimible (HTML listo para exportar a PDF):** [docs/folleto-es.html](./docs/folleto-es.html) | [docs/brochure-en.html](./docs/brochure-en.html)

---

## Contacto y consultas

¿Querés ver una demostración en vivo o implementar flujos automatizados de producción de video y capacitación?

- **Desarrollador:** Orlando
- **WhatsApp:** [+54 381 472-0355](https://wa.me/543814720355)
- **Correo electrónico:** [info@mastercode.net.ar](mailto:info@mastercode.net.ar)
- **GitHub:** [github.com/osposto](https://github.com/osposto)

---

<div align="center">
<sub>© 2026 Orlando — Repositorio público de demostración. El código fuente completo es propietario y puede revisarse en demostración privada bajo consulta.</sub>
</div>
