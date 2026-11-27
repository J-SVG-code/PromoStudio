# PromoStudio PWA

Aplicación web progresiva (PWA) para generar videos publicitarios mostrando las funciones reales de tus aplicaciones desde GitHub Pages.

## Archivos incluidos
- `index.html`: Aplicación principal de PromoStudio (vinculada a `manifest.json` y `sw.js`).
- `manifest.json`: Manifiesto PWA con enlaces de iconos (`icon-192.png` y `icon-512.png`) listo para empaquetar como app nativa (por ejemplo, con PWABuilder).
- `sw.js`: Service Worker para soporte offline y carga rápida.
- `promo-bridge.js`: Conector que puedes incluir en tus otras aplicaciones para detectar botones/pestañas reales y ejecutar recorridos automáticos.

## Nota sobre los iconos en `manifest.json`
El manifiesto apunta a:
- `https://j-svg-code.github.io/promostudio/icon-192.png`
- `https://j-svg-code.github.io/promostudio/icon-512.png`

Asegúrate de subir tus archivos `icon-192.png` (192x192 px) y `icon-512.png` (512x512 px) a la raíz del repositorio `promostudio` en GitHub Pages antes de generar el paquete nativo.
