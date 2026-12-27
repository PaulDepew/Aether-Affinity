# Aether Affinity

A character quiz for players in the world of Aeterno. Twelve questions narrow a player down to one Aether element, two close elements, and a pull between Order and Chaos.

## Files
- `index.html`: the whole page (text, scoring and styling)
- `diagram.webp`: the Aether color diagram
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Hosting on GitHub Pages
In the repository, open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.

## Editing
In `index.html`, `E` holds each element's reading, traits and Order/Chaos value (1 to -1), `Q` holds the first nine questions, and `F` holds the last three. In `Q`, the first element listed for an answer gets 3 points and the other two get 1.5.
