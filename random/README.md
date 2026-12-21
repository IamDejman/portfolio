# Random number, word, coin flip, dice roll and card draw

A standalone static site served at https://random.ayodejieluwande.com. It lives
in this repo for convenience but is not part of the portfolio app: nothing in
`src/` imports it and the Next.js build does not serve it.

- `index.html` is the whole app (markup, styles and script). There is no build step.
- Five modes share one page, one form and one Generate button, and each has its
  own path: a number between a minimum and maximum (`/`), a word from a typed
  list (`/word`), a coin flip (`/coin`), one or two six-sided dice (`/dice`) and a
  card from a full deck of 52 (`/card`).
- `vercel.json` serves `index.html` at those paths. A new mode needs its key
  added to the rewrites there.
- Every mode opens empty and draws nothing until Generate is pressed. Until then
  the coin hovers and spins, the dice hovers and tumbles and the card hovers
  and turns. Nothing is saved between visits.
- The coin, the dice and the card are drawn as 3D objects with CSS transforms.
  The script poses them each frame and shades every face from a fixed light;
  there is no library and no canvas.
- To add another mode, follow the steps in the comment above `modes` in the script.
- `fonts/` holds the self-hosted Manrope and Unbounded files with their OFL licences.

To deploy, point a separate static project at this repo with `random` as its
root directory and no build command, then attach the subdomain to that project.

To preview locally:

```bash
python3 -m http.server 8000 --directory random
```

Open http://localhost:8000/. Switching mode works from there, but this server
has no rewrites, so loading `/word` directly gives a 404.
