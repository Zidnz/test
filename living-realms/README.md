# The Living Realms

Prototipo en texto de un RPG de un solo jugador: fundas un gremio, te ausentas años y al volver preguntas por qué cambió todo.

La simulación está escrita en Python y corre dentro del navegador con Pyodide. No necesita servidor.

## Publicarlo en GitHub Pages

1. Sube `index.html`, `realms.json`, `.nojekyll` y este archivo a la raíz del repositorio.
2. En Settings, Pages: Deploy from a branch, rama `main`, carpeta `/ (root)`.

Abrir `index.html` con doble clic no funciona: el navegador bloquea la lectura de `realms.json`. Para verlo en tu PC: `python -m http.server` y abre `http://localhost:8000`.
