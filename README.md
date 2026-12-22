# Tennis bracket optimizer

Given the draw of a knockout tennis tournament and the Elo ratings of the players, this notebook computes:

- the exact probability that each player wins each round;
- the bracket with the highest expected number of correctly predicted matches.

Both problems are solved with dynamic programming. On a 128-player draw the plain recursive version of the first algorithm takes 24 minutes, with dynamic programming it takes 19 milliseconds.

I chose the topic and designed the algorithms myself. The case study is the men's singles draw of the Australian Open 2026.

![Optimal bracket of the Australian Open 2026, from the quarter-finals on](figures/optimal_bracket.png)

## The model

The probability that player i beats player j comes from their Elo ratings:

```
p_ij = 1 / (1 + 10^((elo_j - elo_i) / 400))
```

The matches are assumed to be independent of each other.

## Algorithm 1: probability of winning each round

The players that i can meet in round t are exactly the ones in the opposite half of their section of the draw. So the probability of winning round t is the probability of getting there, times the probability of beating each possible opponent weighted by the probability of meeting them:

```
P[i][0] = 1
P[i][t] = P[i][t-1] * sum over j of P[j][t-1] * p_ij      (j in the opposite half)
```

The plain recursive version computes the same values over and over, and its cost grows faster than any polynomial. With dynamic programming each value is computed once and saved in a table. The space needed is the same in both cases, Θ(N log N).

| | Without dynamic programming | With dynamic programming |
|---|---|---|
| Time | Ω(N^((log₂N + 1)/2)) | Θ(N²) |
| Function calls for N = 128 | 2,147,342,208 | 17,280 |
| Measured time for N = 128 | 24 min | 19 ms |

![Execution time with and without dynamic programming](data/timing_plot.png)

I measured the times on my laptop (AMD Ryzen 7 7730U, Python 3.14), one run for each size.

## Algorithm 2: the optimal bracket

A bracket has to be consistent: whoever plays in round t must have won all the previous rounds. With N players there are 2^(N-1) consistent brackets, too many to try them all, so I used dynamic programming again. S[i][t] is the highest expected number of correct matches in the section of the draw of i up to round t, among the brackets where i wins that section:

```
S[i][0] = 0
S[i][t] = S[i][t-1] + max over j of S[j][t-1] + P[i][t]      (j in the opposite half)
```

The champion is the player with the highest S in the last round. From there the bracket is rebuilt with a depth-first visit of the beaten opponents. The cost is Θ(N log N).

Always picking the favourite doesn't work. For example, take four players with semi-finals A-C and B-D, where A beats B 55% of the time, A beats C 60%, A beats D 92%, B beats C 55% and B beats D 90%. A is the favourite in every match, but the bracket with A as champion gets 1.85 matches right on average, while the one with B as champion gets 1.94, because B has a much easier semi-final.

## Results

The five players with the highest probability of winning the tournament. Each column is the probability of reaching that round (R2 is the final):

| | R64 | R32 | R16 | R8 | R4 | R2 | Winner |
|---|---|---|---|---|---|---|---|
| Jannik Sinner | 0.966 | 0.937 | 0.849 | 0.805 | 0.733 | 0.618 | 0.439 |
| Carlos Alcaraz | 0.971 | 0.923 | 0.835 | 0.757 | 0.651 | 0.535 | 0.301 |
| Novak Djokovic | 0.929 | 0.848 | 0.714 | 0.580 | 0.424 | 0.159 | 0.074 |
| Alexander Zverev | 0.811 | 0.678 | 0.557 | 0.420 | 0.266 | 0.105 | 0.035 |
| Daniil Medvedev | 0.860 | 0.706 | 0.550 | 0.341 | 0.209 | 0.074 | 0.023 |

According to the model, the optimal bracket gets on average 76.8 matches right out of 127. The table with all the players and the full bracket are in the notebook.

## Limits

- The probabilities are exact with respect to the model, not to reality: they are only as good as the Elo ratings.
- The ratings stay fixed for the whole tournament, and injuries, withdrawals and recent form are not considered.
- The tournament was already over when I did the project. I only used the ratings from before it started, but I didn't compare the prediction with the real results: the project is about the algorithms.

## Notes on the code

The code is basic Python on purpose. The loops and the explicit indices follow the pseudocode I used to prove the correctness and compute the costs, and the counter of the function calls is there to check them. For the same reason I wrote MergeSort by hand instead of calling a library function. The ratings are in an array indexed by position in the draw, because its size never changes and the algorithm only needs to read from it.

## Data

Both algorithms work with any Elo ratings and any knockout draw where the number of players is a power of two. For the case study I used the hard court Elo ratings of 12 January 2026 by Jeff Sackmann / TennisAbstract.com and the official draw of the tournament.

The data files are not included in the repository, so the notebook shows the results but doesn't run as it is. To run it you need two files in `data/`:

- `atp_elo_2026_01_12.tsv`: tab-separated, with at least the columns `Player` and `hElo`;
- `draw_ao2026.tsv`: one player per line, in draw order, without a header and with the names spelled as in the ratings.

You also need numpy, pandas and matplotlib. The cell that measures the times takes about 25 minutes, and you can skip it because the times are already saved in `data/`.

## Files

- `tennis_bracket_optimizer.ipynb`: the notebook, with all the results
- `data/`: the measured times and their plot
- `figures/`: the bracket shown above

## Reference

The same approach appears in Kaplan and Garstka ([2001](https://doi.org/10.1287/mnsc.47.3.369.9769)), *Management Science* 47(3), 369-382. I found the paper after designing the algorithms.

## License

The code is under the MIT license. The license does not cover the ratings and the draw, which belong to their owners.
