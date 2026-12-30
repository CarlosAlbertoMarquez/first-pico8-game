# first-pico8-game

Mi primer juego hecho con [PICO-8](https://www.lexaloffle.com/pico-8.php): un pequeño shooter espacial en 128×128 píxeles.

## Cómo jugar

Necesitas PICO-8 para ejecutarlo.

- Desde la consola de PICO-8: copia `first.p8` en tu carpeta de cartuchos, escribe `load first.p8` y luego `run`.
- Desde Windows: `pico8.exe -run first.p8`.
- Con el plugin de PICO-8 para VS Code: abre `first.p8` y pulsa `Ctrl+Shift+B`.

## Controles

| Tecla | Acción |
| --- | --- |
| Flechas | Mover la nave |
| X | Disparar (mantén pulsado para disparo automático) |
| Z o X en las pantallas de inicio / game over | Empezar o volver a empezar |

## Qué incluye

- Pantalla de inicio y pantalla de game over.
- Nave con sprite animado al girar y llama del motor animada.
- Fondo de estrellas en movimiento con distintas velocidades y colores.
- Disparo con sonido y flash de boca de cañón, con varias balas en pantalla a la vez y cadencia automática al mantener X.
- Enemigos animados que aparecen arriba y se mueven por la pantalla; al dispararles sumas 1 punto y sale otro.
- Colisiones nave-enemigo: al tocarte pierdes una vida, suena un efecto y ganas 40 frames de invulnerabilidad (la nave parpadea); al quedarte sin vidas pasas a game over.
- La nave no puede salir de la pantalla.
- Nave, balas y enemigos guardados como tablas de objetos.
- Marcador de puntuación y 4 vidas.

## Créditos

Hecho siguiendo la serie [Pico-8 Tutorial - Shmup](https://www.youtube.com/playlist?list=PLea8cjCua_P3Sfq4XJqNVbd1vsWnh7LZd) de [Lazy Devs](https://www.youtube.com/@LazyDevs) en YouTube.
