# Monty Hall Power Card Simulation

Interactive browser demonstration for a simplified one-player version of the
Power Card Monty Hall research project.

## Current experiments

- Baseline stay vs. switch
- Partial Shuffle Card
- Peek Card under the current two-door peek assumption
- Full shuffle-probability sweep from p = 0 to 1
- Comparison of simulated and theoretical switching probabilities

## Mathematical model

For n doors:

P(switch win) = (1 - p)((n - 1) / n) + p(1 / 2)

For 20 doors:

P(switch win) = 0.95 - 0.45p

## GitHub Pages

Upload `index.html` to a GitHub repository, then enable GitHub Pages in:

Settings -> Pages -> Deploy from a branch -> main -> / (root)

The site will then be available through the GitHub Pages URL shown by GitHub.

## Research note

The Peek Card currently assumes that Peek occurs after Monty has reduced the
game to two unopened doors. Under that rule, Peek provides perfect information.
The timing/rule should be finalized before reporting Peek as a final result.
