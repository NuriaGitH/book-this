# Book this

Aplicación web para escanear con el móvil la cubierta exterior completa de un libro (**contraportada + lomo + portada**) y exportarla como una única imagen plana a **300 DPI**, lista para imprenta.

Optimizada para Samsung Galaxy Z Flip 6 (Chrome Android). Todo el procesado se hace en el navegador con OpenCV.js; las imágenes no salen del dispositivo.

## Uso
1. Abre la app publicada en GitHub Pages con Chrome (requiere HTTPS para la cámara).
2. Chrome › ⋮ › **Añadir a pantalla de inicio** para usarla como app.

## Funciones
- Cámara trasera a 4K con linterna y bloqueo AE/AF; importación desde galería o URL.
- Captura manual o barrido guiado con franja de solape del 30 %.
- Unión automática (AKAZE/ORB + RANSAC) y enderezado a medida física real (mm/cm, presets).
- Limpieza de etiquetas con pasada extra alineada (máscara gaussiana o seamlessClone).
- Ensamblaje alternativo por secciones con ajuste de 4 esquinas, recorte final.
- Exportación PNG/JPG con metadatos 300 DPI (pHYs / JFIF).
