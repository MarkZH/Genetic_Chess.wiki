# Board Evaluation Function

## Method
The board evaluation function is given by the following:

```
// From Genome.cpp

// The perspective variable indicates which color the player is currently thinking about.
double Genome::evaluate(const Board& board, Color perspective) const
{
    return score_board(board, perspective) - score_board(board, opposite(perspective));
}

double Genome::score_board(const Board& board, Color perspective) const
{
    double score = 0;
    for(const auto& gene : genome)
    {
        score += gene->evaluate(board, perspective);
    }

    return score;
}
```
Each gene evaluates the board by
```
// From Gene.cpp

double Gene::evaluate(const Board& board, Color perspective) const
{
    return scalar*score_board(board, perspective);
}
```
with the `score_board(...)` function overridden in each derived Gene class. The return values of `score_board(...)` are normalized so that they return values mostly in the range of [0, 1]. This way, only the scalar values determine the importance of the Gene's score in the Genome scoring function. Without this normalization, for example, increasing the valuation of each piece in the Piece_Strength_Gene would cause the Total_Force_Gene and the Opponent_Pieces_Targeted_Gene to increase in importance without mutating. Normalizing the `score_board(...)` functions to [0, 1] separates the Gene's rating of a board from the Gene's importance in the Genome calculation.

The regulatory Genes (Piece Strength, Branch Pruning, Last Minute Panic, and Look Ahead) return 0 since they have other jobs.


## Gene Pool Management
For this run, all gene parameters were allowed to range from negative infinity to infinity with two exceptions. The `Look_Ahead_Gene::look_ahead_constant` and the `Last_Minute_Panic_Gene::minimum_time_required` parameters were restricted to non-negative values since there is no selection pressure once they attain negative values. All negative values result in the same behavior (usually early returns with no effect), so mutations become random walks with no selection pressure.

The gene pool is run in the following way:

1. Create 16 Genetic_AIs, mutating them randomly 100 times each. The number of AIs was chosen to be double the number of cores on my computer so all games could be run in parallel.
2. Create a list of indices (0-15), shuffle them and use the shuffled list to pair up AIs for games. Even numbered indices play white, odd play black, and adjacent indices play each other.
3. All AIs paly a game of chess.
      - If a game ends in a win (by checkmate or time forfeiture), the loser is kicked out and replaced with the offspring of the mating of the winner and loser.
      - If a game ends in a draw, nothing happens, except with small probability that one AI is replaced by the offspring of the other and a randomly generated AI (similar to step 1).
4. Goto step 2.

The time for each game oscillates up and down from 10 to 120 seconds, changing by 1 second every 10 rounds. This timing scheme was a compromise between getting a decent number of generations and allowing the AIs to look ahead to future moves.

## Results Coming Soon
Genetic_Chess has undergone major revision since last writing, so next results will be posted after the next long run.