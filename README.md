# Dr. Finn's Games

Browser versions of the solo roll-and-write games in *Dr. Finn's Book of Solo Strategy and Word Games* by Steve Finn.

## Games

| Game | Folder | Status |
|---|---|---|
| My Perfect City | [`my-perfect-city/`](my-perfect-city/) | Complete |
| Pen Pals | [`pen-pals/`](pen-pals/) | Complete |
| Word Wrap | [`word-wrap/`](word-wrap/) | Complete |

## Structure

```
index.html          Landing page that links to every game
my-perfect-city/
  index.html        My Perfect City (single self-contained file)
pen-pals/
  index.html        Pen Pals (single self-contained file)
word-wrap/
  index.html        Word Wrap (single self-contained file with an embedded word list)
```

Each game is one self-contained `index.html` in its own folder. Games have no build step and no external dependencies. Open the file in a browser, or serve the repository root with any static web server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Adding a game

1. Create a folder named after the game in lowercase with hyphens, for example `word-wrap/`.
2. Put the game in `word-wrap/index.html`.
3. Link the game's title in its header to `../` so players can return to the game list.
4. Use a `localStorage` key prefix unique to the game, for example `wordwrap.`, because all games share one origin.
5. Add a list item for the game to the root `index.html` and a row to the table above.

## Conventions

- Rules follow the printed rulebook and score sheet. Record any rule interpretation in the game's rules screen.
- Layouts are built for phones first and also work on desktop.
- Text follows a plain, direct style.
