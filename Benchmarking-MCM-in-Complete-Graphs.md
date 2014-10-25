MCM in general graphs uses Gabow (1976) which performs in O(n^3).

Note that odd-size graphs take slightly longer than even, perhaps due to blossom expansion.

![MCM in Complete Graph is O(v ^ 3)](https://github.com/jaredbeck/graph_matching/blob/master/benchmark/mcm_general/complete_graphs/plot.png)

Plot generated using gnuplot. Benchmark scripts and data may be found in `/benchmark`. 