# Juegos CMillonario para CleverTap

| Juego | Ver | App (In-App) | Web (Web Pop-up) |
|---|---|---|---|
| Slot Millonario | [Abrir](https://czamorarios.github.io/TragamonedasCM/web/tragamonedas-web.html) | `app/tragamonedas-app.html` | `web/tragamonedas-web.html` |
| Encuentra el Diamante | [Abrir](https://czamorarios.github.io/TragamonedasCM/web/mina-web.html) | `app/mina-app.html` | `web/mina-web.html` |
| Tesoro del pirata | [Abrir](https://czamorarios.github.io/TragamonedasCM/web/tesoro-web.html) | `app/tesoro-app.html` | `web/tesoro-web.html` |

## Qué cambiar en la configuración
Está al inicio de cada archivo, en **CONFIGURACIÓN**. Cambia solo lo que va entre comillas y el número de `monto`:
- Títulos, textos y botón.
- Premio: monto, cupón (`codigo`) y liga (`url`). El cupón va en los dos lugares y **ya debe existir**; el monto es solo texto.
- Sonido y vibración: `true` o `false`.

Haz el mismo cambio en app y en web. **Después hay que copiar el archivo completo y pegarlo en CleverTap**: cambiarlo en GitHub no actualiza el juego.

## Qué cambiar en GitHub
Solo los logos de `assets/`. Se actualizan solos en todos los juegos en unos 10 minutos:
- Mismo nombre, formato `.webp`, hasta 20 KB.
- No borrar ni renombrar: se rompe la imagen en los juegos activos.

## No tocar
Lo que está debajo de la configuración, ni usar la versión de app en web o al revés: los botones dejan de funcionar.
