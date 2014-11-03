Maximum Cardinality Matching in Bipartite Graphs currently uses the naïve Augmenting Path algorithm, which performs in O(e * v) where e is the number of edges, and v, the number of vertexes.  I know that this is inefficient compared to the Hopcroft-Karp algorithm which performs in O(e * sqrt(v)) in the worst case.

![MCM in Complete Bigraph is O(e * v)](https://github.com/jaredbeck/graph_matching/blob/master/benchmark/mcm_bipartite/complete_bigraphs/plot.png)

Plot generated using gnuplot.  Benchmark scripts and data may be found in `/benchmark`.