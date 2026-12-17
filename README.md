# Diario Valorant

Veremos cuantas partidas gano o pierdo.....

App de Android para apuntar partidas de Valorant y guardar clips.

- `index.html`: la pantalla de la app. La app la baja de aquí (GitHub Pages) cuando hay una versión nueva.
- `DiarioValorant.apk`: la app para instalar.

## Cómo sacar una versión nueva

1. Cambia `index.html` y sube el número en `<meta name="app-version" content="N">`
   y en `var CUR=N` del actualizador (los dos iguales, y mayores que el anterior).
2. No quites el comentario `<!-- diario-valorant-app -->` ni el script del actualizador:
   sin ellos la app ignora la versión nueva.
3. Sube los cambios. Al abrir la app con internet sale «Hay una versión nueva» → Actualizar.

Las partidas y los clips se guardan en el móvil y no se tocan al actualizar.

## Expediente Discord

Otra app en la carpeta `discord/`: quién la lía más en el Discord (Izan y Julen), apuntar incidentes e historial.

- `discord/index.html`: su pantalla. La app se actualiza desde aquí (mismo sistema: subir `app-version` y `CUR`, y no quitar `<!-- expediente-discord-app -->`).
- `discord/ExpedienteDiscord.apk`: la app para instalar.

## Mis Juegos

App en la carpeta `juegos/`: sala recreativa con los 10 juegos (Niliki Networks, Duelo de Leyendas, Escuadrón Estelar, Capibara Saltarín, Mina de Gemas, Secuencia de Memoria, Mates de Primaria, Zona Zombie, Tres en Raya y Casino).

- `juegos/index.html`: su pantalla, con los 10 juegos dentro. La app se actualiza desde aquí (mismo sistema: subir `app-version` y `CUR`, y no quitar `<!-- mis-juegos-app -->`).
- `juegos/MisJuegos.apk`: la app para instalar.
