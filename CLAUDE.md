# Dr. Finn's Games

This repository holds browser versions of the games in *Dr. Finn's Book of Solo Strategy and Word Games*. See README.md for the folder structure and the steps to add a game.

## Rules for working in this repository

- Each game is a single self-contained `index.html` in its own folder. No build step, frameworks or external requests.
- Game rules must match the printed rulebook and score sheet. When the rulebook is ambiguous, ask the repository owner and record the decision in the game's rules screen.
- Design for phones first: touch targets of at least 44 px, a fixed action bar at the bottom, no horizontal scrolling.
- Match the visual style of `pen-pals/index.html` (colours, cards, header, modals) so the games look like one set.
- Each game uses its own `localStorage` key prefix.
- When a game is added, update the root `index.html` list and the README table.
- Test each game in headless Chromium at a phone size and a desktop size before committing.

## Pen Pals rule decisions confirmed by the owner

- After the first turn, a new fence must connect to a fence the player drew. Touching only the outside wall does not count.
- Four or more animals of one type in a one-bucket area score 15 points.
- Titles: Farmer 55+, Apprentice 50-54, Farmhand 45-49, Milker under 45.
- There is no pass option. A one-segment special-rule fence can always be placed.

## My Perfect City rule decisions

- Banks: each bank scores 2 for its row and 2 for its column when that line contains all five features. The scoring example in the book (two banks in one qualifying row score 4, total 15) confirms this.
- Houses: the app picks the row and column that score the most.
- Parks of 5 or more trees score 6, the same as 4. The book lists scores only up to 4 trees. Confirmed by the owner.
- Game end: a tile counts as fitting if it fits with a power the player has not used yet. Confirmed by the owner.
- Titles (from the owner): Mayor 35+, City Planner 30-34, Architect 25-29, Contractor under 25.

## Word Wrap rule decisions

- Shapes may be rotated and flipped. The rulebook example shows the four orientations of the zigzag shape.
- "Adjacent" means sharing a side with a square of the previous shape.
- If the shape cannot touch the previous shape, it may touch any earlier shape (rulebook). If it cannot touch any shape, the app lets it go anywhere that does not overlap. The rulebook does not cover this case.
- Letters placed on earlier turns are fixed. Letters placed this turn can be moved until the player presses Next turn.
- Word checking uses the 3- to 7-letter words of the npm package `word-list` 4.1.0 (MIT licence), embedded in the page in a prefix-coded block. A player can press "Count it" to score a word that is not in the list.
- Titles (from the score sheet): You Cooked 115+, Lit 100-114, Sick 90-99, Mid under 90.
