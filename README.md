# Field Goal

A one-button American football field goal game. Time the kick against a moving aim marker, then watch the wind push the ball toward the uprights. Every make speeds the marker up and strengthens the wind.

**Play it:** https://fieldgoal.kevinlewis.net/
**Project write-up:** https://kevinlewis.net/projects/field-goal/

## How to play

- **Click** (or tap) to kick. The ball launches at the angle the aim marker is pointing when you click.
- The kick scores 3 points if the ball is between the uprights and above the crossbar when it reaches the goal.

## How it works

- **Aiming:** a circle sprite moves back and forth across the screen as the aim indicator. Its speed increases as the score goes up.
- **Wind:** a random wind value, within a threshold that grows with the score, adjusts the ball's horizontal velocity while it is in the air.
- **Scoring:** once the ball reaches the goal line, the game checks it against the left post, the right post and the crossbar.
- **Retries:** one miss ends the run, and a click starts the next one, so the loop stays fast.

## Built with

- [crisp-game-lib](https://github.com/abagames/crisp-game-lib), a small JavaScript framework for one-button arcade games
- Plain JavaScript; the game code is in [`fieldgoal/main.js`](fieldgoal/main.js)

## Run it locally

The game is static files. Serve the repo folder with any static server and open `game.html`:

```
npx serve .
```

`index.html` is the site page that wraps the game; `game.html` runs the game on its own. If WebGL is unavailable, the game falls back to canvas.

## Credits

Made for a school one-button game prompt (2021). I coded the mechanics and the overall design. The background lights are by [Rohan Jhangiani](https://github.com/ro-j0).
