# OpenCV Arcade Console / Consola arcade con OpenCV

[English](#english) | [Español](#español)

## English

A Nintendo 3DS–style console simulator drawn entirely with **OpenCV**: two screens, hinge and buttons rendered frame by frame, a game menu navigated with the keyboard or the mouse, and games that are loaded dynamically from the `Juegos/` folder.

Games included: Snake, Tetris, Space Invaders, Breakout, a maze, a ball game, a memory/pairs game and a Pokémon game. There are also webcam versions of the console and a drawing app (`Nintendopaint.py`).

- `Main.py` — draws the console and the menu and loads each game with `importlib`.
- `Nintendocamara.py`, `nintengojuegoscamara.py`, `Nintendopaint.py` — webcam versions and drawing app.
- `Juegos/` — the games and their assets.
- `manualNintendo.md`, `manualPokemon.md` — user manuals (Spanish).

### Run

```bash
pip install -r requirements.txt
cd "Proyecto ID arcade"
python Main.py
```

Controls: arrow keys / `a`-`d` to move through the menu, Enter to start a game, Esc to go back, `q` to quit.

## Español

Simulador de una consola estilo Nintendo 3DS dibujado solo con **OpenCV**: dos pantallas, bisagra y botones pintados fotograma a fotograma, menú de juegos que se maneja con teclado o ratón, y juegos que se cargan dinámicamente desde la carpeta `Juegos/`.

Incluye Snake, Tetris, Space Invaders, Breakout, laberinto, pelota, parejas y un juego de Pokémon, además de versiones con webcam y una app de dibujo. Los manuales están en `manualNintendo.md` y `manualPokemon.md`.

Para ejecutarlo: `pip install -r requirements.txt`, entra en `Proyecto ID arcade` y lanza `python Main.py`.

## License / Licencia

MIT — see [LICENSE.txt](LICENSE.txt).
