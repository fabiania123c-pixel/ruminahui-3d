# Coliseo Rumiñahui 3D · Ticketing demo

Prototipo de selección de asientos en 3D para el Coliseo General Rumiñahui (Quito).
El público elige su localidad, ve la vista real desde su asiento y compra; el promotor ve un mapa de calor de ventas.

## Cómo correrlo

Es un solo archivo, `index.html`. No necesita instalar nada.

- **Opción rápida:** abre `index.html` en el navegador.
- **Recomendado (VS Code):** instala la extensión **Live Server**, clic derecho en `index.html` → *Open with Live Server*.
- **Con terminal:** `python3 -m http.server 8000` y abre http://localhost:8000

Necesita internet: carga three.js (r128) y fuentes de Google desde CDN.

## Qué incluye

- Portada del evento y selector de evento (Reik + Carlos Rivera, KAPO)
- Flujo en 3 pasos: Localidad → Asientos → Tu vista y pago
- Varias entradas juntas o uno por uno, "Mejores asientos", carrito con temporizador
- Vista previa en vivo al pasar el mouse por un asiento
- Plano 2D sincronizado, recorrido automático
- Panel del promotor con mapa de calor y sugerencias

## Dónde editar

Todo está en `index.html`:
- `EVENTS` → eventos, localidades, precios y colores
- `VIEWS` / `OV()` → posiciones de cámara
- `/* ================= Escenario` → escenario, pantallas y luces

Precios y ventas son simulados. Prototipo · Modo Crucero.
