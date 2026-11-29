# AGENTS.md

Tetris vanilla: HTML5 Canvas + CSS + JS. Sin dependencias, sin build, sin tests, sin linter.

## Run

No hay servidor de dev ni `package.json`. Abrir `index.html` directo, o:

```
python3 -m http.server 8000
```

Verificación = abrir en navegador y jugar. No hay comando de test/lint que ejecutar.

## Git

- Repo git con remote SSH: `git@github.com:lmasahiro/tetris.git` (branch `main`).
- El token HTTPS del keychain pertenece a otra cuenta (`lmasahiro-dev`) y devuelve 404 al hacer push. **Usar SSH**, no HTTPS.

## Architecture

- 3 archivos planos. `game.js` contiene toda la lógica (~300 líneas) y se carga con `<script src>` clásico al final del `<body>` — sin módulos, sin `import`/`export`, sin IIFE.
- Todo el estado son `let` globales en `game.js` (`board`, `current`, `next`, `score`, `paused`, `animId`…). Sin encapsulación; cualquier función los lee/escribe.
- `init()` es el único punto de reset (lo usa también el botón "Reiniciar"). Estado nuevo → inicializar ahí.
- Loop: `requestAnimationFrame` + acumulador `dropAccum` contra `dropInterval`. `draw()` corre cada frame; la pieza baja solo cuando se acumula el intervalo.

## Gotchas

- `canvas#board` en `index.html` está hardcodeado a `300x600` = `COLS×BLOCK` × `ROWS×BLOCK`. Cambiar `COLS`/`ROWS`/`BLOCK` exige editar el HTML.
- **Game Over no detiene el loop.** `endGame()` hace `cancelAnimationFrame(animId)` pero se llama dentro de `loop()`, que vuelve a registrar rAF al final. No asumir que `gameOver` corta la ejecución.
- `togglePause()` llama `loop()` directo al reanudar → arranca una cadena rAF nueva. Cuidado con acumular cadenas en pausas repetidas.
- `drawNext()` centra asumiendo grid 4×4 (`offX`/`offY` usan `4`). Piezas con otra dimensión máxima se descentran.

## Conventions

- ES6+ vanilla: `const`/`let`, arrow functions, spread. No introducir bundler ni frameworks.
- Identificadores en inglés; texto de interfaz en español (`lang="es"`).
- `README.md` es detallado y preciso; actualizarlo cuando cambie comportamiento o parámetros.
