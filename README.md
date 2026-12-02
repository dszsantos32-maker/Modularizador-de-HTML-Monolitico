# Modularizador de HTML Monolítico

Herramienta diseñada para transformar archivos **HTML monolíticos** (como los generados al prototipar rápidamente con IA) en una estructura de proyecto limpia, ordenada y lista para seguir escalando, con versiones en **HTML/Web**, **escritorio (`.exe`)** y **móvil (`.apk`)**.

## ¿Por qué existe este proyecto?

Cuando empiezas una aplicación en un solo archivo `.html`, todo funciona rápido al principio, pero a medida que el proyecto crece se vuelve difícil saber dónde termina el diseño, dónde empieza la lógica o cómo mantener el código sin hacer scroll infinito.

Este proyecto resuelve ese salto: toma tu documento HTML monolítico, utiliza un **árbol de carpetas por defecto** listo para usar y genera automáticamente los archivos separados y enlazados entre sí.

## Ediciones del proyecto

- **Versión Web / HTML (`index.html`):** funciona directamente en el navegador, sin instalación.
- **Versión Escritorio (`.exe`):** pensada para trabajar localmente en Windows con acceso directo y flujo rápido.
- **Versión Móvil (`.apk`):** orientada a revisar, modularizar o gestionar proyectos desde Android.

*(Las versiones `.exe` y `.apk` se irán incorporando a medida que avancen sus respectivos empaquetados/compilaciones).*

## Características principales

- **Entrada enfocada y clara:** acepta únicamente código o archivos **HTML monolíticos** (`.html` / `.htm`).
- **Árbol de carpetas por defecto:** incluye una estructura base lista (`index.html`, `assets/css/styles.css`, `src/main.js`) editable según tus necesidades.
- **Separación y enlace automático:** extrae bloques `<style>` y `<script>` inline hacia sus respectivos archivos y actualiza las referencias `<link>` y `<script type="module" src="...">` en el HTML limpio.
- **Revisión, edición y descarga directa:** permite inspeccionar o ajustar cada archivo generado y descargar el proyecto completo en `.zip`.

## Cómo usarlo

1. Abre la versión **Web (`index.html`)**, ejecuta el **`.exe`** o instala el **`.apk`** (según la edición disponible).
2. Pega tu código HTML monolítico o sube un archivo `.html`.
3. Usa el árbol de carpetas por defecto (o personalízalo si deseas).
4. Haz clic en **Modularizar y generar**.
5. Revisa los archivos resultantes y descárgalos individualmente o en un `.zip`.

## Autoría y créditos

Creado y mantenido por **[Tu Nombre o Usuario de GitHub]**.  
Si utilizas, adaptas o compartes este proyecto, agradezco que mantengas la atribución correspondiente.

## Licencia

Este proyecto se distribuye bajo la **Licencia MIT**. Consulta el archivo `LICENSE` para más detalles.
