# GymFit

Aplicación web de rutinas de gimnasio: arma la rutina según los indicadores y el objetivo de cada persona, muestra cada ejercicio con un personaje 3D, cronometra el entrenamiento y lleva el conteo de calorías y el progreso.

## Cómo está hecha

Es un sitio estático: no necesita compilarse ni instalar nada. Netlify publica la carpeta tal como está.

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Toda la aplicación: pantallas, estilos y lógica |
| `personaje.json` | El personaje 3D con su esqueleto |
| `manifest.webmanifest` | Datos para instalarla en el celular (nombre, ícono, colores) |
| `sw.js` | Permite abrirla sin internet después de la primera visita |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Íconos de la aplicación |
| `netlify.toml` | Le indica a Netlify qué carpeta publicar |

## Datos

Todo se guarda en el dispositivo de cada persona (perfil, mediciones, comidas, sesiones y fotos). No hay servidor ni base de datos.
