# PromoStudio PWA (v5 Uso Real)

## Qué hace ahora para usar la función de verdad
1. **Rellena campos visibles automáticamente:** Al entrar a una sección o activar una función, `promo-bridge.js` escribe valores de ejemplo acordes al campo (texto, números, cantidades o referencias) y dispara los eventos `input` y `change` para que la app reaccione como si alguien estuviera escribiendo.
2. **Pulsa botones de acción:** Después de completar campos (o en una vista activa), busca y ejecuta botones como *Agregar*, *Registrar*, *Guardar*, *Calcular*, *Generar*, *Crear*, *Vender* o *Cobrar*.
3. **Soporte para encadenar pasos (`->`):** En una escena puedes escribir acciones como `click:Inventario->Agregar` para que primero abra la pestaña o sección y luego ejecute la acción interna.
