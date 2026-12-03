# Inventario El Maestro · Demo

Demo de una app de inventario para ferretería. Los datos son ficticios.

## Publicar en GitHub Pages

1. Crea un repositorio público (por ejemplo `inventario-demo`).
2. Sube **todos** los archivos de esta carpeta (Add file → Upload files → Commit changes).
3. Settings → Pages → Source: **Deploy from a branch** → Branch: `main` y `/ (root)` → Save.
4. En 1–2 minutos queda en `https://TU-USUARIO.github.io/inventario-demo/`.

## Usar la demo

- PIN de todos los usuarios: **1234**.
- "Ajustes de la demo": número de WhatsApp para los pedidos, reiniciar demo, inventario vacío e instalar como app.
- Escanear: la cámara lee el código sola. Si no hay permiso de cámara, se puede tomar una foto o escribir el número.

## Actualizar

Sube el archivo nuevo con el mismo nombre. Si cambiaste `index.html` o `data.json`, cambia también el número de `VERSION` en `sw.js` (por ejemplo de `inv-demo-v7` a `inv-demo-v8`) para que las tablets que la tienen instalada descarguen la versión nueva.
