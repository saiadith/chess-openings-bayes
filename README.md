# how much is a chess opening worth?

Bayesian hierarchical model of 326k Lichess rated blitz games (March 2016, games of 10+ moves) that separates opening effects from player strength. Everything is in `chess_openings.ipynb`, with outputs.

- Ratings explain almost all of the result. Adding opening effects improves held-out log loss only from 0.7627 to 0.7622; a typical opening is worth roughly 16 rating points.
- Raw win rates overstate small-sample openings by up to 5x (Damiano Defense: +15.1 pp raw, +2.5 pp adjusted).
- About 15% of openings have 90% intervals excluding zero, led by the Queen's Gambit Accepted family (+3 to +4.6 pp for White).
- Gambit-type lines help White more at lower ratings (skill-slope sd 0.037, 94% interval 0.021 to 0.052); individual slopes are exploratory.

Model: ordered logistic (loss, draw, win) with rating difference, White's first-move edge, a skill-dependent draw band, and opening effects pooled within opening families. Fitted in PyMC (NUTS, 4 chains; max R-hat 1.0, no divergences).

Run: open the notebook in Colab and run all cells (about 15 to 20 minutes).

Limits: one month and one time control; opening names mark the last book position; players choose openings, so some selection bias remains.
