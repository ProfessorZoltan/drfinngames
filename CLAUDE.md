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
