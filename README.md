# Dr. Finn's Games

Browser versions of the solo roll-and-write games in *Dr. Finn's Book of Solo Strategy and Word Games* by Steve Finn.

## Games

| Game | Folder | Status |
|---|---|---|
| Cosmic Run | [`cosmic-run/`](cosmic-run/) | Complete |
| Crunch the Numbers | [`crunch-the-numbers/`](crunch-the-numbers/) | Complete |
| Leftover Letters | [`leftover-letters/`](leftover-letters/) | Complete |
| Little Flower Shop | [`little-flower-shop/`](little-flower-shop/) | Complete |
| My Perfect City | [`my-perfect-city/`](my-perfect-city/) | Complete |
| Nanga Parbat | [`nanga-parbat/`](nanga-parbat/) | Complete |
| Pen Pals | [`pen-pals/`](pen-pals/) | Complete |
| Spell It Out | [`spell-it-out/`](spell-it-out/) | Complete |
| Word Wrap | [`word-wrap/`](word-wrap/) | Complete |

## Structure

```
index.html          Landing page that links to every game
cosmic-run/
  index.html        Cosmic Run (single self-contained file)
crunch-the-numbers/
  index.html        Crunch the Numbers (single self-contained file)
leftover-letters/
  index.html        Leftover Letters (single self-contained file with an embedded word list)
little-flower-shop/
  index.html        Little Flower Shop (single self-contained file)
my-perfect-city/
  index.html        My Perfect City (single self-contained file)
nanga-parbat/
  index.html        Nanga Parbat (single self-contained file)
pen-pals/
  index.html        Pen Pals (single self-contained file)
spell-it-out/
  index.html        Spell It Out (single self-contained file with an embedded word list)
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
