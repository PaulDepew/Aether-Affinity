# Aether Affinity

A character quiz for players in the world of Aeterno. Fifteen questions, drawn from a pool of 45, narrow a player down to one Aether element, two close elements, and a pull between Order and Chaos.

## Files
- `index.html`: the whole page (text, scoring and styling)
- `diagram.webp`: the Aether color diagram
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Players can copy or save their full result as an image. The function `paint` in `index.html` draws it.

## The journey through all three quizzes
[Aether Affinity](https://pauldepew.github.io/Aether-Affinity/), [Suggested Culture](https://pauldepew.github.io/Suggested-Culture-Aeterno/) and [Faiths of Aeterno](https://pauldepew.github.io/Faiths-of-Aeterno/) build one character together, in any order.
- The bar at the top shows what the player has so far. The character is saved in their browser and shared by all three sites.
- Each result nudges the next quiz: 3 points for a strong tie, 1.5 for a lighter one, in every direction.
- When all three are known, from the quizzes or chosen from a list, **Character** opens one combined report: how the three fit together, everything for the character sheet, lore, questions and notes. It can be copied as an image, as text or as a link.
- `journey.js` does all of this and is the same file in every site. It is generated, so do not edit it. After changing lore, gifts or emblems in any site, run `node tools/build-journey.mjs` in the Faiths-of-Aeterno repository, with the three repositories side by side in folders named `aether-affinity`, `suggested-culture-aeterno` and `faiths-of-aeterno`. Then upload all three.

### The encyclopedia

Every affinity, people, faith and patron has its own entry. Each part stays locked until its quiz has given a suggestion, so the suggestion always comes first. Runner-up suggestions, match rows and patrons link straight to their entries.

Any entry can be chosen for the character, whatever the quiz suggested. A link such as `#read=people.salt` or `#read=faith.wave.wave1` opens one entry, if its part is unlocked. "Start a new character" locks everything again.

## Hosting on GitHub Pages
In the repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

## Editing
In `index.html`:
- `E` holds each element's reading, traits, glow color and Order/Chaos value (1 to -1).
- `AB` holds the abilities each element grants. The Foundry module (Grimmhaus Automations) has its own copy, so change both.
- `Q` holds the story questions. The first 27 have four answers and come in groups of three; the other 12 have six answers and come in groups of two. Each quiz uses two four-answer groups and three six-answer groups. The first element listed for an answer gets 3 points; the others get 1.5 (four answers) or 2 (six answers). To keep the quiz fair, every question must use all twelve elements once, and every element must come first exactly once in each group.
- `F` holds the last three questions, with two versions of each.
