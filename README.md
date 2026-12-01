# Bahareque · Joya de Cerén

Página web interactiva que explica el sistema constructivo en bahareque a partir de un modelo 3D.
Haz clic en cada sistema o elemento para acercarte y ver su descripción e imágenes.

**Estado:** versión de prueba, en desarrollo.

## Estructura

- `index.html`: la página (visor 3D con Three.js, textos y lógica de interacción).
- `modelo/bahareque.glb`: modelo exportado desde Rhino (un nodo por capa).
- `img/`: imágenes de cada sistema y elemento.

## Ver en local

```
python -m http.server 8765
```

Luego abre http://localhost:8765
