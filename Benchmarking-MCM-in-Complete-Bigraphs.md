Maximum Cardinality Matching in Bipartite Graphs currently uses the Augmenting Path algorithm, which performs in O(e * v) where e is the number of edges, and v, the number of vertexes.

Currently, MCM on a complete 500 vertex bigraph takes about 7 seconds.  I'm not satisfied with this, and I know that the algorithm I'm using is inefficient compared to the Hopcroft-Karp algorithm which performs in O(e * sqrt(v)) in the worst case.

I'm using the naïve Augmenting Path algorithm, which I expected to perform in O(e * v).  Here are my results:

![MCM in Complete Bigraph is O(e * v)](https://github.com/jaredbeck/graph_matching/blob/master/benchmark/plot/mcm_bipartite/complete_bigraphs/plot.png)

Plot generated using gnuplot and:

* Scripts
  * [benchmark/benchmark_mcm_bipartite.rb][1]
  * [benchmark/plot/mcm_bipartite/complete_bigraphs/mcm_complete_bigraphs.gnuplot][2]
* Data
  * [benchmark/plot/mcm_bipartite/complete_bigraphs/plot_data.txt][3]

[1]: https://github.com/jaredbeck/graph_matching/blob/master/benchmark/benchmark_mcm_bipartite.rb
[2]: https://github.com/jaredbeck/graph_matching/blob/master/benchmark/plot/mcm_bipartite/complete_bigraphs/mcm_complete_bigraphs.gnuplot
[3]: https://github.com/jaredbeck/graph_matching/blob/master/benchmark/plot/mcm_bipartite/complete_bigraphs/plot_data.txt 