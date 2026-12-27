# Aether Affinity

A character quiz for players in the world of Aeterno. Twelve questions, drawn from a pool of 33, narrow a player down to one Aether element, two close elements, and a pull between Order and Chaos.

## Files
- `index.html`: the whole page (text, scoring and styling)
- `diagram.webp`: the Aether color diagram
- `.nojekyll`: tells GitHub Pages to serve the files as they are

Players can copy or save their full result as an image. The function `paint` in `index.html` draws it.

## Hosting on GitHub Pages
In the repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

## Editing
In `index.html`:
- `E` holds each element's reading, traits, glow color and Order/Chaos value (1 to -1).
- `Q` holds the 27 story questions, in groups of three. Each quiz uses three whole groups. The first element listed for an answer gets 3 points and the other two get 1.5. To keep the quiz fair, every question must use all twelve elements once, and every element must come first exactly once in each group.
- `F` holds the last three questions, with two versions of each.
