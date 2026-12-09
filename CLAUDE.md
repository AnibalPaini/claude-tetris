# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Tetris en JavaScript vanilla + HTML5 Canvas. Sin dependencias, sin `package.json`, sin build, sin linter ni tests. Los textos de la UI y la documentación están en español.

## Ejecutar

Abrir `index.html` en el navegador o servir la carpeta con cualquier servidor estático:

```bash
python -m http.server 8000   # luego http://localhost:8000
npx serve .
```

No hay suite de tests: los cambios se verifican jugando en el navegador.

## Arquitectura

Tres archivos: `index.html` (DOM + dos `<canvas>`), `style.css` (tema oscuro), `game.js` (toda la lógica). `game.js` se carga como script clásico al final del `<body>`, sin módulos: obtiene los elementos del DOM por `id` al cargarse y todo el estado del juego vive en variables globales (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`…) que `init()` reinicia.

Puntos que requieren leer varias partes para entenderse:

- **El valor de cada celda es a la vez el tipo de pieza y el índice de color.** Las matrices de `PIECES[n]` contienen el número `n` en sus celdas ocupadas; `merge()` copia ese número al `board` y `drawBlock()` lo usa para indexar `COLORS`. Al agregar o cambiar piezas hay que mantener alineados `PIECES`, `COLORS` y el `* 7` de `randomPiece()`.
- **Toda validación de movimiento pasa por `collide(shape, x, y)`**, que permite `y` negativo (por encima del tablero). Rotación (`tryRotate`, con kicks `[0,-1,1,-2,2]`), movimiento lateral, gravedad en `loop`, soft/hard drop y la pieza fantasma (`ghostY`) dependen de ella.
- **Ciclo de vida de una pieza**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` mueve `next` a `current`, genera una nueva `next` y llama a `endGame()` si la pieza recién aparecida ya colisiona.
- **Game loop**: `requestAnimationFrame(loop)` acumula `dt` en `dropAccum` y baja la pieza al superar `dropInterval`. Pausa y game over detienen el loop con `cancelAnimationFrame(animId)`; al reanudar se resetea `lastTime` para no acumular el tiempo en pausa.
- **Nivel/velocidad**: `level = floor(lines / 10) + 1` y `dropInterval = max(100, 1000 - (level - 1) * 90)` se recalculan en `clearLines()`; el valor inicial `1000` está repetido en `init()`.
- **Overlay compartido**: el mismo `#overlay` sirve para PAUSA y GAME OVER; se cambia el texto de `#overlay-title` / `#overlay-score` y se alterna la clase `hidden`.

## Acoplamientos HTML ↔ JS

- `<canvas id="board">` debe medir `COLS × BLOCK` por `ROWS × BLOCK` (300 × 600 por defecto). Si se cambian `COLS`, `ROWS` o `BLOCK` en `game.js`, hay que ajustar `width`/`height` en `index.html`.
- `<canvas id="next-canvas">` (120 × 120) asume una grilla de 4 × 4 con celdas de 30 px (`NB` en `drawNext()`).
- Los controles listados en el panel de `index.html` y en el `README.md` deben actualizarse si cambia el manejador de `keydown`.

## CI / GitHub Actions

`.github/workflows/` usa `anthropics/claude-code-action@v1` con el secret `CLAUDE_CODE_OAUTH_TOKEN`: `claude.yml` (menciones `@claude`), `claude-code-review.yml` (review de PRs) y `claude-issue-triage.yml` (al abrir o editar el cuerpo/título de un issue asigna labels y publica/actualiza un comentario de diagnóstico). El triage solo usa labels existentes: los tipos por defecto de GitHub más `area: gameplay|ui|controles|rendimiento` y `prioridad: alta|media|baja`; si se renombran o agregan áreas, actualizar también el prompt del workflow.
