# Competitive programming reference

C++ reference snippets, training notes and worked contest problems. The examples below show how choosing a graph algorithm depends on what the problem asks you to minimize.

## Graph algorithms

| Question | Approach | Implementation |
| --- | --- | --- |
| What is the cheapest path from one starting point with nonnegative edge weights? | Dijkstra with a min-priority queue. Skip outdated entries after a better path is found. | [Single-source shortest paths](Graph/reference/Dijkstra_Algorithm) |
| What if we need distances between every pair of vertices? | Floyd–Warshall updates a distance matrix and records intermediate vertices to rebuild paths. | [All-pairs shortest paths](Graph/reference/floyd) |
| Which roads should we add to connect all towns at minimum total cost? | Merge towns already connected by roads, then apply Kruskal’s algorithm to the remaining components. | [UVa 10147 · Highways](Graph/problems/DSU/10147%20-%20Highways) |
| Where do two paths to the root of a tree first meet? | Binary lifting stores ancestors at powers of two so each query can skip levels. | [Lowest common ancestor](Graph/reference/LCA%20Solver) |

## Run the Highways example

Three towns lie on a straight road at positions 0, 1 and 3. Towns 1 and 2 are already connected. The shortest new link joins towns 2 and 3.

From the repository root, use GNU C++17. The source file has no extension, so `-x c++` selects the language. Defining `ONLINE_JUDGE` makes the program read standard input.

```sh
g++ -x c++ -std=c++17 -O2 -DONLINE_JUDGE "Graph/problems/DSU/10147 - Highways" -o highways
printf '1\n3\n0 0\n1 0\n3 0\n1\n1 2\n' | ./highways
```

Expected output

```text
2 3
```

The program compares squared distances. Squaring preserves the order of nonnegative lengths, so Kruskal can choose the next road without computing square roots.

## More topics

- [Segment trees](Data%20Structure/segment) cover range queries, point updates and lazy propagation.
- [Dynamic programming problems](dynamic%20programing/problems) include knapsack and solution reconstruction.
- Explore the [search techniques collection](Search%20Techniques) for more practice.

Some reference files rely on aliases or macros from a contest template. Files with a `main` function are intended to be compiled separately.

For more practice, see my [LeetCode solutions](https://github.com/MaTb3a/Leetcode) and [C++ and algorithms tutorials in Arabic](https://www.youtube.com/@MaTb3a).
