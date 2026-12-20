# Clash Royale AI Mobile v0.3
PWA de simulación táctica independiente, pensada para navegador Android.

## Incluye
- Seguimiento de cartas enemigas observadas y ciclo estimado de 8 registros.
- Predicción heurística de posibles cartas rivales con porcentajes normalizados entre candidatas.
- Analizador del mazo propio y evaluación de cartas asequibles.
- Recomendación de defensa según amenaza detectada.
- Motor de tiempo de demostración: 1x en el primer minuto, 2x en el segundo minuto y prórroga configurable con x2 y luego x3.
- Piloto automático heurístico dentro de la arena simulada.
- PWA con manifest y service worker.

## Límites
No se conecta al juego oficial ni lee la pantalla, cartas ocultas, elixir ni ciclo real del rival. El enemigo es simulado. Las probabilidades son puntuaciones heurísticas, no probabilidades calibradas. El piloto no es una red neuronal ni un modelo PPO entrenado.

## Uso
Publica estos archivos en un hosting HTTPS estático. Abre la URL en Chrome Android y elige menú ⋮ > Instalar aplicación. Para pruebas locales, sirve la carpeta con un servidor web; abrir index.html como archivo no activa el service worker.
