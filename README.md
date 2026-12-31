# Money basics: a beginner's money game for India

A free, mobile-first learning game that teaches saving and investing in India from zero.
Hop across 12 floating 3D islands, one short lesson each, with quizzes, calculators,
a scam-spotting game, XP, levels, streaks and badges.

## What's inside

- `index.html`: the whole site in one file (HTML, CSS and JavaScript).
- `.nojekyll`: tells GitHub Pages to serve the file as it is.

The 3D world uses three.js r128, loaded from cdnjs. If 3D can't load, the site shows a
simple list of islands instead, so lessons always work. Progress is saved in each
visitor's own browser (localStorage); nothing is sent anywhere.

## Put it online with GitHub Pages (free)

1. Create a public repository on GitHub and add `index.html` and `.nojekyll` to the main branch.
2. In the repository, open Settings > Pages.
3. Under "Build and deployment", choose "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

## Updating the figures

Rates and rules were checked on 31 Dec 2026 (inflation, RBI repo rate, small savings rates,
SBI FD rates, tax rules). Search `FIGS`, `CHEAT` and the lesson text in `index.html` to update
them, and change the "Checked on" date.

## Disclaimer

For learning only, not personal financial advice. People in the stories are made-up examples.
