# 🧠 Brain Games Arcade

**Live demo:** https://knarf24.github.io/brain-games-arcade/

**The problem:** most free puzzle apps are full of ads, ask you to sign up, and need a connection. Families and schools
want short, healthy screen time that actually trains thinking: logic, memory, spelling and number sense.

**The app:** four classic brain games in one page, free, with no ads and no sign-up. It works on a phone and keeps
working offline after the first visit (you can add it to your home screen).

- **🔢 2048:** swipe tiles and join equal numbers to reach 2048 (planning ahead). One-step undo.
- **🎯 Mastermind:** crack a hidden code of 4 colours in 10 tries (logic). Option for no repeated colours.
- **🔤 Hangman:** guess the word letter by letter, with 75 words in 5 topics and a clue that costs a life (spelling).
- **🐮 Cows and Bulls:** guess a secret 4-digit number from bulls and cows clues (number logic).

What ties them together:

- **Daily puzzles:** everyone gets the same four puzzles each day, so a class or family can compare. Copy your result
  to share it (the code games share an emoji grid, without spoilers).
- **Coach:** in Mastermind and Cows and Bulls it shows how many codes still fit your clues, and can suggest the guess
  that narrows things down the most (Knuth's minimax idea). Hints cost points, so it teaches without giving it away.
- **Streak and stats:** a daily streak, games played, wins and best scores, saved only on your device.

All game logic is **Python** (`arcade.py`) running **inside your browser** with [Pyodide](https://pyodide.org).
It is hosted free on GitHub Pages.

Built by combining four GeeksforGeeks Python projects:

| GeeksforGeeks project | What it does here |
|---|---|
| [2048 Game in Python](https://www.geeksforgeeks.org/python/2048-game-in-python/) | The 2048 board: slide, merge, new tiles, win and game-over checks, plus undo |
| [Mastermind Game using Python](https://www.geeksforgeeks.org/python/mastermind-game-using-python/) | The colour code game with exact and near clues, and the coach |
| [Hangman Game in Python](https://www.geeksforgeeks.org/python/hangman-game-python/) | Word guessing with topics, clues and the drawing |
| [Cows and Bulls game](https://www.geeksforgeeks.org/python/python-cows-and-bulls-game/) | The secret-number game, with a coach that counts the numbers still possible |

## How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture/architecture-dark.svg">
  <img src="docs/architecture/architecture-light.svg" alt="Architecture diagram of Brain Games Arcade: the player's moves go to the page, which sends each one as a JSON command to call() in arcade.py; Python runs the four games, the coach, the daily puzzles and stats, and the page keeps stats in the browser and copies results to share." width="640">
</picture>

The page draws the boards and sends every move to `arcade.py` as one JSON command through `call()`. The Python holds all the game rules, the coach, the daily puzzles and the stats, and runs in the browser through Pyodide, so nothing leaves the device.
Every box is linked to the code it describes in the [interactive version](https://frank-ncube-portfolio.vercel.app/architecture/brain-games-arcade.html).
The diagram was made with [Archify](https://github.com/tt-a1i/archify) from `docs/architecture/architecture.archify.json`, checked against commit `2a80d92`.

## Files

| File | What it is |
|---|---|
| `arcade.py` | All the game rules, scoring, daily puzzles, coach and stats (Python, standard library only) |
| `web/` | The page: `index.html`, `main.js` (drawing, taps, swipes, saving stats), `style.css`, `sw.js` (offline and saved Python), `pyfast.js` (quick Python start), and Pyodide in `web/pyodide/` |
| `desktop.py` | Play the same games in a terminal: `python desktop.py` (add `--daily` for today's puzzles) |
| `tests/test_arcade.py` | Tests, including the coach solving 15 random codes of each game: `python tests/test_arcade.py` |
| `build_site.sh`, `.github/workflows/pages.yml` | Builds `_site/` and publishes it to GitHub Pages |

## Controls

- **2048:** swipe on a phone, or arrow keys / WASD; Z to undo.
- **Mastermind:** tap colours (or keys 1 to 6), tap a peg to remove it, Enter to check.
- **Hangman:** tap letters or type them.
- **Cows and Bulls:** tap or type digits, Backspace, Enter.

## Privacy

Nothing leaves your device. Stats are kept in your browser's local storage, and "Reset my stats" deletes them.

## Fast loading

The page shows straight away and Python starts in the background, so nothing waits on a
"Starting Python" screen. Anything that needs Python simply waits for it if you are quicker.

- **Saved on the device** (`web/sw.js`): after the first visit, Python (Pyodide) and its packages are kept in
  the browser, so a refresh or a later visit doesn't download them again. Every app on the same site shares
  that one saved copy. The app's own files are still fetched fresh, so updates show up right away.
- **Quick restart** (`web/pyfast.js`): the first visit also saves a snapshot of a freshly started Python.
  Later visits restore it instead of starting Python from scratch (about 1.2 s down to 0.3 s on a laptop).
  If the snapshot can't be used (for example after a Pyodide upgrade), Python starts normally and a new one
  is saved.
- `build_site.sh` writes the Pyodide version into `sw.js`, so upgrading `web/pyodide/` needs no other change.


## License

MIT. Pyodide is MPL-2.0.
