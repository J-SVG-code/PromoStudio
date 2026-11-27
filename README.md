# PromoStudio PWA (v2 Inteligente)

## Novedades de esta actualización
1. **Filtro inteligente en `promo-bridge.js`:** Ignora automáticamente botones administrativos (`Cerrar Sesión`, `Cancelar`, `Aviso`, `Guardar`, etc.) y prioriza pestañas y módulos comerciales (`Ventas`, `Inventario`, `Caja`, `Fiados`, `Suscripción`, etc.).
2. **Redactor comercial automático:** Convierte cada función detectada en una frase publicitaria orientada al beneficio del cliente.
3. **Scroll y clics en contenedores internos:** Detecta contenedores con scroll propio (`overflow-y: auto`) y abre menús desplegables si una opción está oculta.
4. **Modo Grabar en Celular (Pantalla Completa):** Oculta los controles de edición y deja únicamente el lienzo vertical 9:16 con cuenta regresiva de 3 segundos para grabarlo limpio desde el teléfono.

## Archivos incluidos
- `index.html`
- `promo-bridge.js` (recuerda reemplazar también este archivo en las apps donde lo hayas enlazado)
- `manifest.json`
- `sw.js`
- `README.md`
