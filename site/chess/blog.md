# Can a chess engine evolve its own piece values and piece-square tables?

dec 2026

I wrote a chess engine in C over the last few months, mostly in the gaps between exams. I took the classical approach, since this was one of the projects I used to learn C and get comfortable with data structures and algorithms. I kept improving it on and off whenever I had time and interest, but a few things kept bothering me. One was the evaluation. The textbook values I had copied from the Chess Programming Wiki worked, but I didn't know why. Why is a bishop ten more than a knight? Why is the rim penalty 50 and not 30? I had no story for them.

Around the same time I got interested in other fields, like OS schedulers and genetic algorithms. That made me wonder: what if I treated those weights as a genome (372 free values, or 188 with file symmetry, pawn pinned at 100) and let self-play evolve them? Delete every number in the evaluation, keep only the move generator and the search, and see what the games put back. Genomes play each other, the winners breed, and a fraction mutate. GAs are metaheuristics, so this was never meant to find the globally optimal solution anyway.

I knew [Texel tuning](https://www.chessprogramming.org/Texel%27s_Tuning_Method) would have been cheaper and better: take a pile of positions with known results, do gradient descent on the evaluation error, done. But I wanted to watch the thing evolve, and a [genetic algorithm](https://algorithmafternoon.com/books/genetic_algorithm/) is a very good thing to watch.

## What was actually being evolved

A chess engine's evaluation is usually a sum of material and position. Mine used the usual numbers: pawn 100, knight 320, bishop 330, rook 500, queen 900, plus six 8x8 piece-square tables.

```
score(white) = sum over pieces: color * (material[piece] + pst[piece][square])
```

The `pst` is a [piece-square table](https://www.chessprogramming.org/Piece-Square_Tables): 64 numbers per piece, one for each square. It's a crude way of saying "knights like the centre" or "the king should tuck himself away after castling." The engine adds the table value for whatever square the piece is standing on.

A centipawn is one hundredth of a pawn. It's the unit chess engines use to talk about small advantages: +0.3 means "about a third of a pawn better." The pawn is pinned at 100 and the king at 0. That pin matters more than it sounds. [Alpha-beta](https://www.chessprogramming.org/Alpha-Beta) only compares scores; it doesn't care whether a position is +1.0 or +100. If every weight could scale freely, the engine would have no fixed unit. Pinning the pawn makes every other number a centipawn value.

So the genome is the whole evaluation: four material values and six tables.

Generation 0 is pure noise: material within ±25, table entries within ±12. Nothing in it knows a queen beats a pawn. In one sample game against a depth-3 evolved genome, it dropped a knight on move 3, a bishop on move 5, and a queen on move 7, and got mated in 22 moves. It's hard to watch and hard to look away from.

## The breeding program

A genetic algorithm is a fancy name for a simple loop. Start with a population of random guesses. Play games. Keep the guesses that did well. Breed them. Repeat.

Mine worked like this. Each generation had 32 genomes and 32 balanced opening positions. Every genome played 8 colour-swapped games as itself and got picked as the opponent in about 8 more, so about 16 games per genome and 256 per generation. The top 8 were copied unchanged. The other 24 came from tournament selection (pick three at random, keep the best), crossover, and Gaussian mutation that shrank over time. Material mutated three times as often as the square tables, because I wanted the big values to move first. Games ended at mate, stalemate, the 50-move rule, repetition, or 160 plies. One run was 120 generations, 30,720 games, on 16 threads.

Sixteen games is not many. It's enough to separate a genome that hangs its queen from one that does not, and not much else.

![The GA loop: 32 genomes play 256 games per generation, the top 8 survive unchanged, and the other 24 are bred from tournament selection, crossover and mutation](https://ahhyoushh.github.io/assets/darwins-chess/fig9_ga_loop.png)

**Each generation plays 256 games, keeps the top 8, and breeds the other 24. `eval.c` never enters this loop.**

![Pipeline: random Gen 0, evolved at depth 1, 2, 3 over three seeds, then measured against Stockfish 19 and eval.c](https://ahhyoushh.github.io/assets/darwins-chess/fig0_experiment_diagram.png)

**Same three random starting populations (seeds 42, 43, 44) go through depth 1, 2 and 3. Everything is measured against Stockfish and `eval.c` at the end.**

It isn't [reinforcement learning](https://en.wikipedia.org/wiki/Reinforcement_learning) either. The GA never learns which move or which weight won a game. It only sees one score per genome ("this vector got 6.5/10") and treats the engine as a black box.

Four things kept the test honest:

1. `eval.c` never reached training. I only read its weights afterwards, to see how close the evolved tables got.
2. Capture ordering used fixed values (100/320/330/500/900). Random early weights would otherwise wreck pruning. The move actually played was still chosen by the evolved leaf scores.
3. Each colour got its own [transposition table](https://www.chessprogramming.org/Transposition_Table) (a cache of positions it has already searched, 65,536 entries), cleared before every game.
4. [Quiescence search](https://www.chessprogramming.org/Quiescence_Search), the extra search that only looks at captures at the end, was capped at 10 plies. With random weights a piece can be worth zero or less, and capture chains ran for minutes.

## The first runs were bad

The first two runs were seed 42: depth 1 for 200 generations (107 seconds) and depth 3 for 100 generations (16 minutes 46 seconds). Both used all 372 weights, uniform crossover, and scored draws as 0.5.

The depth-1 run ended with knight 318, bishop 406, rook 387, queen 954. A bishop worth more than a rook. My guess is that one ply plus captures makes an open diagonal look immediately valuable and a slow rook look useless, but I did not test that. The depth-3 run looked saner: knight 324, bishop 322, rook 474, queen 989. It still only scored 26.6% (17/64) against `eval.c` at depth 3.

Two things were wrong. By generation 99, only 32% of depth-3 games were decisive, so most of the fitness signal was draws. And the tables were noisy: the knight table's correlation with the textbook one was 0.176, and the king table had a -93 on h4. Uniform crossover was part of the problem. It takes each square from either parent independently, so neighbouring squares that only make sense together get shuffled.

I changed three things for every later run:

1. `--sym` mirrored each table along the files, so a-file equals h-file. That cut the free square weights from 368 to 184. `eval.c` is mirrored the same way.
2. BLX crossover (alpha 0.25) samples each child weight from the interval between the two parents, widened by 25% of its span, instead of picking one parent's value.
3. Draws by repetition, the 50-move rule, and the 160-ply cap score 0.35 in training. Stalemate stays 0.5, and evaluation matches score draws as 0.5, so the numbers stay comparable.

I changed all three at once, so I can't tell you which one did the work.

I also skipped CMA-ES, OpenAI-ES, and a two-stage schedule that freezes material before tuning squares. None of them are GAs, and the two-stage schedule would be me injecting my own chess knowledge into the process. The loop follows Brownlee's [*Genetic Algorithm Afternoon*](https://algorithmafternoon.com/books/genetic_algorithm/).

## Nine runs

With the loop fixed, I ran the actual experiment: nine runs, depths 1, 2 and 3, seeds 42, 43 and 44, 120 generations each. The table is the final elite from each depth, averaged over the three seeds.

| Training depth | Knight | Bishop | Rook | Queen | Rook/Bishop | Knight table r vs eval.c |
|---|---|---|---|---|---|---|
| 1 | 235 ± 30 | 278 ± 3 | 307 ± 19 | 578 ± 43 | 1.10 ± 0.07 | +0.17 ± 0.24 |
| 2 | 252 ± 28 | 306 ± 23 | 422 ± 15 | 746 ± 122 | 1.39 ± 0.14 | +0.27 ± 0.19 |
| 3 | 239 ± 16 | 273 ± 9 | 410 ± 35 | 777 ± 106 | 1.50 ± 0.12 | +0.44 ± 0.07 |
| `eval.c` | 320 | 330 | 500 | 900 | 1.52 | 1.00 |

![Final material values by training depth, against the textbook eval](https://ahhyoushh.github.io/assets/darwins-chess/fig6_material_by_depth.png)

**The same material numbers as a chart. The rook and queen gain the most with deeper search; the minor pieces barely move.**

The rook and the queen are the interesting part. Between depth 1 and depth 2, the rook goes from 307 to 422 and the queen from 578 to 746. The minor pieces barely move. Depth 3 pushes the rook/bishop ratio to 1.50, close to the textbook 1.52.

But I don't want to overclaim depth 3. The per-run ratios overlap: depth 2 gave 1.23, 1.46 and 1.47; depth 3 gave 1.48, 1.64 and 1.40. I'd claim depth 1 is different from the deeper runs. I wouldn't claim depth 2 and depth 3 are different from each other. Depth 2 ends on the opponent's move and depth 3 on mine, and both give a high rook, so it is not only about which side moves last. A depth-4 run would help separate them. I haven't done one.

Two other things stood out. Every weight ended below its textbook value in absolute terms; the queen was 578-777 against 900. The single-run depth-3 baseline had a queen of 989, so I suspect the new settings compress the values, but that is one run against three. And the knight table got closer to the textbook table with every ply, while the spread between seeds shrank: ±0.24, ±0.19, ±0.07. That is the cleanest trend in the whole experiment.

![Material weights over 120 generations at depth 1, 2 and 3, mean and SD over three seeds, with the textbook values as dashed lines](https://ahhyoushh.github.io/assets/darwins-chess/fig1_piece_genesis.png)

**The shaded bands are ±1 SD over three seeds; the dashed lines are the textbook values. The rook and bishop separate as the search gets deeper.**

![Knight-table correlation with eval.c by training depth](https://ahhyoushh.github.io/assets/darwins-chess/fig7_knight_correlation.png)

**The knight table gets closer to `eval.c` with every ply, and the spread between seeds shrinks.**

## The weights are fitted to their search

I also played every weight set at every depth, matched by seed, 192 games per cell. The result was the part I expected least: the weights do best at the depth they were trained for.

At depth 2, the depth-2 weights beat the depth-1 weights 65.1% ± 2.0%. At depth 3, depth 3 beats depth 1 60.7% ± 3.0%. Depth 1 beats depth 2 at depth 1, but only 54.7% ± 5.5%.

Depth 3 against depth 2 is 57.0% ± 10.8% at depth 3 and 50.0% ± 6.8% at depth 2. I can't separate those two.

My reading is that the evaluation and the search are fitted to each other. The right value of a rook depends on the search it sits under.

![Left: matched-seed matches between weights trained at different depths. Right: score against eval.c at each playing depth](https://ahhyoushh.github.io/assets/darwins-chess/fig4_brain_swap.png)

**Left panel: score of the home-depth weights, ± SD over seeds. Right panel: score against `eval.c`; the purple bars come up in the averaging section.**

## How strong is it outside my own engine?

Numbers inside my own engine are one thing. I wanted a number I couldn't fudge, so I played the weights against Stockfish 19 with `UCI_LimitStrength` at 1320, 1500, 1700 and 1900, 30 ms per move. My side always searched to a fixed depth 3, so only the weights changed. That's 64 games per rung per genome, 192 pooled per depth. The Elo is a maximum-likelihood fit over the rungs. It's Stockfish's own scale at 30 ms, not a rating-list number.

| Weights | Elo (depth 3 search) | Per run |
|---|---|---|
| Gen 0 (random) | 797 ± 201 | single rung, 4.7% vs 1320 |
| Depth 1, 3 seeds | 1525 ± 12 | 1538, 1523, 1514 |
| Depth 2, 3 seeds | 1512 ± 32 | 1523, 1536, 1475 |
| Depth 3, 3 seeds | 1581 ± 24 | 1555, 1604, 1583 |
| Depth 3, average of the 3 | 1607 ± 50 | |
| `eval.c` | 1713 ± 51 | |

![Left: fitted Stockfish Elo per training depth. Right: match score against each Stockfish rung](https://ahhyoushh.github.io/assets/darwins-chess/fig3_winrate_and_sf.png)

**The ± on the depth rows is the SD over seeds. On the random start, the average and `eval.c` it is a 95% interval. Left panel dots are the individual seeds.**

Every evolved set is more than 700 Elo above random. That's the headline. Depth 1 and depth 2 are indistinguishable, even though depth 2 gets the rook/bishop ratio right. So correct-looking ratios didn't buy strength by themselves. Depth 3 is about 55-70 Elo above the other two. With three seeds and spreads of 12-32, I'd call that probably real, not proven.

The match against `eval.c` says the same thing. At every playing depth, the score rises with training depth. At depth 3 it is 25.3%, 33.9% and 34.9% for the depth-1, depth-2 and depth-3 weights. The depth-1 weights lose the most when played at depth 3, which is away from their home depth.

## The accidental ensemble

Then I did something that felt almost too simple. The three depth-3 runs had scored 34.4%, 38.3% and 32.0% against `eval.c` at depth 3. Each run's tables are noisy because fitness comes from about 16 games per genome per generation. So I took the three final weight vectors and averaged them number by number: pawn 100, knight 254, bishop 264, rook 423, queen 792.

This is not an ensemble. It is one engine with one set of tables.

![Individual depth-3 runs against eval.c, their mean, and the three-run average](https://ahhyoushh.github.io/assets/darwins-chess/fig8_seed_average.png)

**The three individual runs sit around 32-38%. Averaging their weight vectors moves the result to 49.2%, just under level with `eval.c`.**

The average scored 49.2% (31.5/64) against `eval.c` at depth 3, 46.9% at depth 2 and 41.4% at depth 1, and 1607 on the Stockfish scale. From the starting position against `eval.c`, it opened `1. Nc3 Nc6 2. Nf3 Nf6 3. d4 d5 4. Bg5 Bf5`, put a knight on e5, castled kingside on move 10, and held level into the late middlegame before dropping an exchange on move 30.

The tables also looked more like the textbook ones. Correlation with `eval.c`: knight +0.625 (up from 0.44 for a single run), bishop +0.434, queen +0.266, pawn +0.234, rook +0.225, king -0.137. The knight table has d5/e5 at +38, c3-f3 at +20, and a rim average of -8.8. On the king's back rank, b1/g1 are +18 and d1/e1 are -5. That is the castled-king shape `eval.c` has too (+30 and 0).

![Pawn, knight and bishop tables: random start, single depth 3 baseline, three-run average, eval.c](https://ahhyoushh.github.io/assets/darwins-chess/fig2a_pst_pawns_minors.png)

**Columns left to right: random start, the single-run depth-3 baseline, the three-run average, `eval.c`. Look at the knight row. The baseline is scattered; the average has the same centre shape as `eval.c`.**

![Rook, queen and king tables, same four columns](https://ahhyoushh.github.io/assets/darwins-chess/fig2b_pst_majors_king.png)

**Same layout. Look at the king row: `eval.c` has -50 in the centre, the average does not.**

Before I ran it, I expected something around 36-38%, near the best single seed. Seeing 49.2% come back from averaging weights surprised me. It's also the number I trust least until I replay it with more games.

My guess at why it works: the errors in each run's squares are independent, and the structure repeats. Averaging keeps the structure and cancels some of the noise. It only makes sense because every run pins the pawn at 100 and uses the same file mirror, so all the vectors share one unit and one layout. I haven't tested any of that.

How much to trust it? 64 games gives a standard error of about 6 points. 49.2% is roughly two standard errors above the 34.9% single-run average. I only built an average at depth 3, so there is no depth-1 or depth-2 control. And there is a conflict I can't resolve: 49% against `eval.c` suggests the two are level, but the Stockfish ladder puts the average about 106 Elo behind, each with ±50. Either could be noise. One possible reason is that evolved weights match `eval.c`'s style better than Stockfish's. I haven't checked.

## What it didn't learn

What the GA missed is just as interesting. I took one depth-3 run, `d3_s42`, and played it against `eval.c` at depth 3, 64 games, swapping in pieces of the textbook eval:

```
d3_s42 as evolved                       34.4%
  + eval.c material                     32.8%
  + eval.c pawn table                   36.7%
  + eval.c king table                   39.8%
eval.c material, no tables at all       19.5%   (12.5/64)
```

Swapping in the textbook material barely moves the result, which is inside the noise at 64 games. Textbook material with no tables scores 19.5%. The tables are where the strength is.

The two tables that help most when swapped in are the king (+5.5 points) and the pawn (+2.3). In the average, the pawn table has almost nothing on ranks 6 and 7, where `eval.c` gives +50 on rank 7. It does penalise the d and e pawns on their starting squares (-32 against -20 in `eval.c`). And the king gets +10 on d5/e5 (+11 on d6/e6) where `eval.c` has -50.

My guesses, both untested: a single king table has to serve both the castled middlegame and the centralised endgame, and 160-ply games rarely reach a promotion, so there is little signal for advanced pawns. A tapered pair of middlegame and endgame tables is the obvious next experiment.

## Compute, and where it stops

Compute is the other limit. The nine runs together took 78.4 minutes of wall time on 16 threads: 75 seconds on average at depth 1, 4.0 minutes at depth 2, 20.9 minutes at depth 3. Nodes from the start position go 40, 256, 1,054, 5,042, 50,465 and 223,335 for depth 1 to 6. Scaling the measured 100-generation times, 100 generations would take about 83 minutes at depth 4 and about 14 hours at depth 5. Those two are projections, not runs.

![Left: nodes searched from the start position by depth. Right: wall time for 100 generations, depth 4 and 5 projected](https://ahhyoushh.github.io/assets/darwins-chess/fig5_depth_scaling.png)

**Left is nodes from the start position. Right is wall time for 100 generations on 16 threads. The two hatched bars are projections.**

## What I'm not sure about

Three seeds per depth is thin. Spreads are 12-35 Elo, so I treat smaller differences as noise. The Elo is Stockfish's `UCI_Elo` at 30 ms with my side at a fixed depth 3; the depth-1 and depth-2 weights are measured away from their training depth. Most cells are 64 games. The random start is anchored by one rung (797 ± 201), so I don't quote a "percent of the gap closed."

One more thing, because it matters for reproducing this: two of the evaluation opening positions were invalid, one with 9 white pawns and one with 3 white bishops. I found them by running Stockfish `perft 1` and counting pieces on every FEN. All 32 training openings were fine. Every Stockfish run, all 9 depth-horizon runs, the 3-seed average, and the baseline match against `eval.c` at depth 3 (17.0/64, 26.6%) were verified on the fixed openings. Only the in-run log columns inside the two earliest single-seed CSV files ran before that check.

## Did it work?

Partly. From random noise it rebuilt a recognisable evaluation: a rook worth clearly more than a bishop once the search is deep enough, knights that want the centre, a king that wants to castle, and around 1500-1600 Elo on the Stockfish scale, without any chess data. It didn't reach my hand-written one. The one average that came close is the result I'd most like to replay with more games before believing it.

---

*Code and runs are available on [GitHub](https://github.com/ahhyoushh/darwins-chess).*

## References

- Jason Brownlee, [*Genetic Algorithm Afternoon*](https://algorithmafternoon.com/books/genetic_algorithm/)
- [Chess Programming Wiki](https://www.chessprogramming.org/)
