# 🎄 Bingo Musical Navideño

Aplicación web estática de **Bingo Musical Navideño** en formato clásico español **3×9** (15 canciones y 12 huecos navideños por cartón), lista para eventos familiares, fiestas o reuniones de empresa, con integración de **Spotify**, código **QR escaneable offline** y soporte completo para impresión A4 y juego en pantalla.

## 🌐 Web publicada

- **Aplicación principal:** [https://giodurane.github.io/Bingo_Navideno/](https://giodurane.github.io/Bingo_Navideno/)
- **Acceso alternativo directo:** [https://giodurane.github.io/Bingo_Navideno/bingonavideno.html](https://giodurane.github.io/Bingo_Navideno/bingonavideno.html)

## ✨ Funcionalidades

- **Formato clásico español 3×9:** generación de entre 1 y 120 cartones únicos con 3 filas × 9 columnas (5 canciones y 4 huecos por fila), evitando filas ganadoras repetidas y secuencias largas de huecos.
- **Impresión A4 optimizada:** vistas configurables de 1, 2, 3 o 4 cartones por hoja A4 (vertical u horizontal), estilos *Color festivo*, *Color suave* y *Blanco y negro*, adornos vectoriales en huecos, hoja de control del presentador paginada y papeletas recortables para sorteo.
- **Juego interactivo en pantalla:** pestaña **Jugar en pantalla** para marcar canciones directamente desde el móvil u ordenador, con detección automática de **Línea** y **¡Bingo!**.
- **Tema claro / oscuro navideño:** selector visual (`Auto`, `Claro`, `Oscuro`) sincronizado con las preferencias del sistema y persistido en `localStorage`, manteniendo contraste accesible y fondo claro garantizado en cartones y códigos QR.
- **Accesibilidad:** navegación completa por teclado (pestañas, casillas y diálogo modal nativo), foco visible, regiones `aria-live` y respeto por `prefers-reduced-motion` y `forced-colors`.
- **Playlist de Spotify y QR escaneable:**
  - Enlace directo a la playlist oficial del evento: [Abrir playlist en Spotify](https://open.spotify.com/playlist/11nQ1ukSMGcMz7pSddt2SG?si=2f9b68ed88e34d3c&pt=26d4f62d995a1413f97bcb8ae071170)
  - Generador QR 100 % local (`qr.js`, sin dependencias ni APIs externas) visible en pantalla, en diálogo ampliado y opcionalmente impreso en cada cartón y en la hoja de control.
- **Editor de canciones personalizable:** permite editar el repertorio (mínimo 15 canciones), añadir 12 villancicos extra sugeridos o restaurar la lista original con persistencia local.

## 🚀 Cómo abrirlo en local

Al ser una aplicación web estática sin dependencias externas ni paso de compilación, puedes abrirla directamente o mediante un servidor HTTP local:

1. **Directamente en el navegador:** abre `index.html` (o `bingonavideno.html`) haciendo doble clic.
2. **Con servidor local (recomendado):**

   ```bash
   # Con Python 3
   python -m http.server 8000
   ```

   Después visita `http://localhost:8000/` en tu navegador.

## 📁 Estructura del proyecto

- `index.html` y `bingonavideno.html`: estructura HTML semántica de la aplicación.
- `styles.css`: estilos con capas CSS, diseño responsive, tema navideño claro/oscuro y `@media print` A4.
- `qr.js`: generador determinista local de códigos QR en SVG.
- `app.js`: lógica del generador 3×9, juego interactivo, gestión de canciones, diálogo modal y selector de tema.
