# Random number, word, coin flip and dice roll

A standalone static site served at https://random.ayodejieluwande.com. It lives
in this repo for convenience but is not part of the portfolio app: nothing in
`src/` imports it and the Next.js build does not serve it.

- `index.html` is the whole app (markup, styles and script). There is no build step.
- Four modes share one page, one form and one Generate button: a number between a
  minimum and maximum (`/?min=1&max=6` opens with that range), a word from a
  typed list (`/#word` opens on it), a coin flip (`/#coin`) and a six-sided dice
  roll (`/#dice`).
- The coin and the dice are drawn as 3D objects with CSS transforms. The script
  poses them each frame and shades every face from a fixed light; there is no
  library and no canvas.
- To add another mode, follow the three steps in the comment above `modes` in the script.
- `fonts/` holds the self-hosted Manrope and Unbounded files with their OFL licences.

To deploy, point a separate static project at this repo with `random` as its
root directory and no build command, then attach the subdomain to that project.

To preview locally:

```bash
python3 -m http.server 8000 --directory random
```
