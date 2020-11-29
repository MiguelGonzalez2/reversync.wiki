# Design of the evaluation function

## Overview
The evaluation of the board is done following these ideas:

- Board metrics: Different sub-functions evaluate the board ussing different criteria, then are combined using a weighted sum.
- Good choice of weights: It's very important to choose the correct weights in order to improve the behavior of the heuristic, even if the separate metrics are good. A genetic algorithm was created to help optimize these weights. The weights are also changed depending on whether the game is on it's opening (moves 1-20), middlegame (moves 21-40) or endgame (41-64), as strategies greatly differ between each scenario.

## Metrics
These 7 aspects are measured:

1. **Mobility**. This simple metric counts the amount of legal moves the player has. The more legal moves, the better, since one can make more choices and expand in the most convenient direction.
2. **Anti-mobility**. This is the amount of legal moves the opponent has. The lower, the better, since hindering your opponent's movements can allow you to force them to make bad moves.
3. **Token difference**. This is actually the winning condition: the side with more tokens ultimately wins the game. If the algorithm could run to the maximum depth (64), this would be the only metric needed to guarantee perfect play, but since that is not realistic, we include it as one of many metrics, and, if maximum depth is reached, the evaluation function gives full weight to this metric. The higher the difference with respect to the opponent, the better. This metric is weighted differently from the rest, using an _arctan_ function to flip its priority in the middle of the game. That is, at the beginning we will give this metric a negative value, causing our player to _evaporate_, that is, to play so that the opponent gains more tokens, greatly improving mobility.

4. **Positional score**. In reversi, there are objectively better squares for tokens to be placed. For example, corners benefit from maximum stability, as a token in a corner cannot be flipped. We assign scores to each tile as follows:

```lisp
( defun positional-scores NIL
'((100 -20 10 5 5 10 -20 100)
(-20 -50 -2 -2 -2 -2 -50 -20)
(10 -2 -1 -1 -1 -1 -2 -10)
(5 -2 -1 -1 -1 -1 -2 5)
(5 -2 -1 -1 -1 -1 -2 5)
(10 -2 -1 -1 -1 -1 -2 -10)
(-20 -50 -2 -2 -2 -2 -50 -20)
(100 -20 10 5 5 10 -20 100)))
```

Scores are added if the player's token is on the given square, and subtracted if it's the opponent token instead. 

5. **Potential mobility**. This counts how many squares make up the _border_ of the opponent, that is, adjacent squares to opponent tokens. These squares can eventually become places where the player can place a token, so we're interested in maximizing the opponent's border, moreso in the opening of the game.

6. **Stability**. This is one of the key factors in reversi, specially past the game's opening. Consider this position:

![stability-image](http://samsoft.org.uk/reversi/stable.gif)

We can see that both black and white have approximately the same amount of tokens, however, the situation is catastrophical for the white player: all their tokens (except D6's) can be eventually flipped (are unstable), whereas black has a great amount of stable pieces (rows 7,8, columns G,H, and F6), which means that they can't ever be flipped in what remains of the game. 

This metric counts how many of the player's pieces are stable. Stable pieces can be detected as follows:

* _Edge-stability_: This is the pattern that occurs, for example, in the negative diagonal of F2 in the previous image. It happens whever every token in a given direction until the edge of the board is of the player's same color. The edge protects the token from being flipped.
* _Smothering-stability_: This occurs in E5 in the previous example. It happens thenever the token is already surrounded by enemy tokens. More precisely, it happens whenever in each of the 8 possible directions one can find a chain of our own tokens, followed by an opponent token.

7. **Unstability**. A piece is considered _unstable_ if it can be captured by our opponent in a single move. It's not the same as anti-mobility, since the opponent can flip several of our pieces in a single move. A piece is unstable if any of it's directions can be captured, that is, if there exists a direction in which one side has an empty square, and the other ends up at an opponent's piece.