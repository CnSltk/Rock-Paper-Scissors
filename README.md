# Rock Paper Scissors: Markov vs Bayesian

Two computer players play 1,000 rounds of Rock Paper Scissors. One follows a hidden pattern, and the other learns that pattern as the game goes on and uses it to win.

## The players
**Player 1 (Markov player)** picks its next move based on its last move. For example, after Rock it usually plays Paper. These habits are stored in a 3×3 table of probabilities called a *transition matrix*.

**Player 2 (Bayesian player)** doesn't know that table. It watches every move Player 1 makes and keeps count of what follows what. With each round it gets a better guess of Player 1's habits, predicts the next move, and plays the move that beats it.

(For the curious: Player 2 uses a Dirichlet prior on each row of the matrix, so learning is just updating counts.)

## What you get
- Final scores for both players
- Player 1's real transition matrix next to what Player 2 learned, so you can see how close it got
- A chart of the scores over time, saved as `rps_scores.png`

![Score chart](rps_scores.png)

## Project structure
| File | What it does |
|---|---|
| `main.py` | Runs the game and prints results |
| `simulation.py` | Plays all the rounds |
| `markov_player.py` | Player 1 |
| `bayesian_player.py` | Player 2 |
| `game.py` | Decides who wins a round |
| `plotting.py` | Prints the matrices and draws the chart |
| `constants.py` | Settings (number of rounds, random seed) |

## Run it
```bash
pip install numpy matplotlib
python main.py
```
To change the number of rounds or the seed, edit `constants.py`.
