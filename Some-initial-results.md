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

1. Create 16 Genetic_AIs, mutating them randomly 100 times each. The number of AIs was choses to be double the number of cores on my computer so all games could be run in parallel.
2. Create a list of indices (0-15), shuffle them and use the shuffled list to pair up AIs for games. Even numbered indices play white, odd play black, and adjacent indices play each other.
3. All AIs paly a game of chess.
      - If a game ends in a win (by checkmate or time forfeiture), the loser is kicked out and replaced with the offspring of the mating of the winner and loser.
      - If a game ends in a draw, nothing happens, except with small probability that one AI is replaced by the offspring of the other and a randomly generated AI (similar to step 1).
4. Goto step 2.

The time for each game oscillates up and down from 10 to 120 seconds, changing by 1 second every 10 rounds. This timing scheme was a compromise between getting a decent number of generations and allowing the AIs to look ahead to future moves.

## Results June 9-11, 2016
The graphs below plot the values of gene parameters versus the Genetic_AI ID number. Newly born Genetic_AIs are assigned sequential IDs, so this shows the gene frequencies in the population over time. A black X near the top of each plot indicates when a newly created, randomly mutated Genetic_AI was introduced to the population. When a game ends in a draw, there is a small chance (currently 5%) that one of the players is replaced with the offspring of this new Genetic_AI and the other player.

The gene pool simulation was run for nearly 2 days and was stopped by a power outage.

Now, the genomes!

### Board Evaluation Genes

![Piece Strength Gene - Pawn](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Piece%20Strength%20Gene%20-%20P.png)
Pawns don't have much value by themselves. Seems reasonable given the other genes that lend it value like the Pawn Advancement Gene.

![Piece Strength Gene - Bishop](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Piece%20Strength%20Gene%20-%20B.png)
A clear upward trend for the Bishop, resulting in a similar valuation to Knights (see below).

![Piece Strength Gene - Knight](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Piece%20Strength%20Gene%20-%20N.png)
Not as steep an upward trend, but knights started at a higher value and ended up valued slightly less than Bishops. This is interesting since Bishops and Knights are usually valued the same by human players.

![Piece Strength Gene - Rook](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Piece%20Strength%20Gene%20-%20R.png)
Rooks get ranked slightly higher than Bishops. Fits with human player conclusions.

![Piece Strength Gene - Queen](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Piece%20Strength%20Gene%20-%20Q.png)
Despite an initial downward trajectory, the Queen takes the rightful place as the most important piece.

The king is excluded from this Gene since it is always on the board and can't be captured. Other Genes handle dealing with attacking the king (Freedom of Movement Gene (checks limit legal moves), Confinement of King Gene, and Protection of King Gene).



![Total Force Gene](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Total%20Force%20Gene%20-%20Scalar.png)
This ended up being the most influential Gene, along with the Opponent Pieces Targeted Gene.

![Opponent Pieces Targeted Gene](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Opponent%20Pieces%20Targeted%20-%20Scalar.png)

![Freedom to Move Gene](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Freedom%20to%20Move%20Gene%20-%20Scalar.png)
This was totally unexpected. Apparently the AIs think having more moves to choose from is a bad thing. Perhaps this goes along with the Look Ahead Constant below in that looking ahead is seen as a burden.

![King Confinement Gene](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_King%20Confinement%20Gene%20-%20Scalar.png)
![King Protection Gene](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_King%20Protection%20Gene%20-%20Scalar.png)
Another surprise. Genes associated with protecting the King, despite initial positive growth, have sharp drops to near zero. Perhaps these genes only become relevant towards the end game, when the values of the other Genes stop changing so much.

![Pawn Advancement Gene](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Pawn%20Advancement%20Gene%20-%20Scalar.png)
Looks like this Gene makes up for the low score given in the Piece Strength Gene. The scalar is probably exaggerated because of the low average score put out by the associated `score_board(...)` return value;

![Sphere of Influence Gene - Scalar](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Sphere%20of%20Influence%20Gene%20-%20Scalar.png)
![Sphere of Influence Gene - Legal Bonus](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Sphere%20of%20Influence%20Gene%20-%20Legal%20Bonus.png)
I don't know what to say about this. It seems that trying to have influence over the whole board isn't useful. In fact, with a negative scalar, this will tend towards moves that concentrate in one section of the board.

### Time Management Genes

![Branch Pruning Gene - Minimum Score Change](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Branch%20Pruning%20Gene%20-%20Minimum%20Score%20Change.png)
If the evaluation of a board position is less than the previous board position evaluation plus this value, then look ahead is cut off early. As time goes on, the AI is will to take more risks in looking down (possibly) temporary setbacks (sacrifices and the like).

![Last Minute Panic Gene - Minimum time required](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Last%20Minute%20Panic%20Gene%20-%20Minimum%20time%20required.png)
If the time left in seconds is less than this value, all further look ahead is cut off. This value seems to stay relatively constant as the time increases from 10 to 120 seconds.

![Look Ahead Gene - Look Ahead Constant](https://github.com/MarkZH/Genetic_Chess/blob/master/results/gene_pool_record_hvznqfdurj.txt_Look%20Ahead%20Gene%20-%20Look%20Ahead%20Constant.png)
This number gets multiplied by the number of seconds remaining in the game to determine how many positions are examined. An initial runaway push to higher values seems to have been struck down by something. The discontinuity lines up with the discontinuities in the Opponent Pieces Target Gene and the sudden reversal of the King Confinement Gene trend.
