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

## Cosmic Run rule decisions

- A die placed on an ally goes on the ally with the same number, as in the rulebook example ("its corresponding ally").
- Circled powers carry over to later turns until used. A power circled on a roll can be used from the next roll on. Open question for the owner.
- One use of Move dice moves any number of dice already placed on planets this turn. Dice on allies cannot be moved. Moved dice do not count as the dice placed after a roll. Open question for the owner.
- Dice cannot be placed on a planet that has already been reached.
- When several alien ships move on one roll, they move in the order alpha, beta, gamma, delta. If one of them causes the special-circumstance loss, the game ends at once.
- A special-circumstance loss shows "Mission failed" with no score and no title. Open question for the owner.
- If the player reaches the last planet, the game ends without an alien turn.
- Titles (from the book): General 50+, Colonel 40-49, Major 30-39, Captain under 30.

## Crunch the Numbers rule decisions

- Dice are placed one at a time. Abilities may be used before, between or after placements while an unused die remains.
- More than one ability may be used in a turn, and more than one on the same die. The rulebook sets no limit. Open question for the owner.
- An ability earned with the last die of a turn stays available for later turns.
- Flip turns a die to its opposite face (1-6, 2-5, 3-4).
- Titles (from the book): Pythagoras 60+, Savant 50-59, Egghead 45-49, CPA under 45.

## Leftover Letters rule decisions

- H is worth 3 on the game sheet's letter chart and 4 on the rulebook's chart. The app uses the sheet value, 3. Open question for the owner.
- A word must have at least two letters. The rulebook sets no minimum. Open question for the owner.
- In the app the two dice are labelled "column" and "row" at random. This replaces "the die further away sets the column".
- The free reroll when all four letters at the dice point are crossed out does not use one of the three rerolls.
- A letter may be used in both its row word and its column word.
- Word checking uses the 2- to 7-letter words of `word-list` 4.1.0, with a "Count it" override.
- Titles (from the book): Anagrammer 200+, Wordsmith 175-199, English Teacher 150-174, MFA under 150.

## Little Flower Shop rule decisions

- $100 counts as Florist. The sheet prints Gardener as $90-100 and Florist as $100-109. Open question for the owner.
- When a price track has no next value, the price stays at the last value ($1). Open question for the owner.
- The same custom order may be chosen on turns 4 and 7. Each copy needs its own items. Open question for the owner.
- Dice are applied in the order the player taps them. If one die fills a column, a second die of that number is wild. Open question for the owner.
- The three rerolls are shared by steps 1 and 2. An item can fill only one custom order. Items left at the end score nothing.
- Titles (from the book): Owner $110+, Florist $100-109, Gardener $90-99, Allergic to Pollen under $90.

## Nanga Parbat rule decisions

- Sections in a region touch when their squares share an edge, including the half-offset edges between pyramid rows (1-2, 1-3, 2-3, 2-4, 2-5, 3-5, 3-6, 4-5, 5-6).
- Each scoring icon can be circled once. When all six icons of an animal type are circled, animals of that type cannot be circled. Open question for the owner.
- Snow Leopard counts different animal types. The rulebook example (region 5, two types, 2 points) confirms this.
- Yak counts circled animals of any type in the shaded section, as in the rulebook example.
- Titles (from the rulebook): Sherpa 50+, Guide 45-49, Hiker 40-44, Day Tripper under 40.

## Spell It Out rule decisions

- A letter multiplier counts in both the across and the down word. The rulebook example scores GREAT as 6, but the written rule gives 7 (the E is on a 2x square). The app follows the written rule. Open question for the owner.
- One reroll rerolls one die or both dice. More than one reroll may be used in a turn. Open question for the owner.
- "Adjacent" means sharing a side. The second letter of a turn may go next to the first letter of the same turn.
- Word checking uses the 2- to 5-letter words of `word-list` 4.1.0, with a "Count it" override.
- Titles (from the book): Will Shortz 100+, Cruciverbalist 80-99, Editor 70-79, Solver under 70.
