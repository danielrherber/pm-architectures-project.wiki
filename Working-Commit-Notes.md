See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed a bug in PMA_TreeGather created in the last commit

Changes
- Changed 

Features
- Added new enhancement termed touched vertex promotion. During the enumeration process, when a vertex has at least one edge, it is termed "touched". Touched vertices are now promoted in the list of available edges for selection as the initial vertex in a new edge over vertices that have not been touched. This enhancement still covers the desired graph structure space because simply rearranging the vertices in the graph generation process produces the same graph structure space. The potential advantage is reducing the number of graphs generated. It has been observed that 1) we want to arrive at graphs that are infeasible earlier in the generation process and 2) we want to select vertices that generate fewer branches (feasible edges) earlier in the generation process. This enhancement is a heuristic that tries to help with both of these observations. Therefore, in some cases, the inclusion of this enhancement has reduced instances of infeasible and isomorphic graphs. Additional analysis is needed. Two versions are included based on depth-first and breadth-first search methods. The algorithm for tree_v11DFS is based on tree_v8 with the touched vertex enhancement. The algorithm for tree_v11BFS is based on tree_v10 with the touched vertex enhancement.
- Added mex creation functions for the new algorithms