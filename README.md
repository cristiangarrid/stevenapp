# Steven App

Asistente para organizar el día: rutinas paso a paso con reloj visual, ideas para el tiempo libre, tareas, metas de la semana, respiración guiada y puntos para canjear por premios.

Es una app web instalable (PWA): se abre desde el enlace de GitHub Pages y se agrega a la pantalla de inicio. No pide iniciar sesión.

## Sincronización entre equipos

Los datos se guardan en Firestore (Firebase), bajo un **código familiar** de 20 caracteres que se escribe una vez en cada equipo. Sin `config.js` completo, la app guarda solo en el equipo.

- `config.js`: la configuración del proyecto de Firebase (no es secreta).
- `firestore.rules`: las reglas que hay que pegar en Firestore > Reglas.

## Archivos

- `index.html`: toda la app.
- `sw.js`: deja la app guardada en el equipo para abrir sin internet.
- `vendor/`: Firebase 11.10.0 (compat), copiado desde npm.
