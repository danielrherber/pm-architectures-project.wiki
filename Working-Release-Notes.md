Release vX

This release includes . The release is based on commit .

**Fixes**
- (b4a6f7e) Fixed bug in InitialPortIsoFilter.m and slightly improved the efficiency
- (034b843) Fixed issue slowing down the python iso checking function using PMA_ChangeFolder.m
- (79a97bc) Fixed performance slowdown when the number of prealocated graph storage was excedded in PMA_EnumerateAlg10.m
- (0b2e600) Fixed bug in GenerateFeasibleGraphs.m where the sorted problem elements were used to create Bm instead of the original problem elements (still might be some bugs related to the line-connectivity constraints if sorting of (C,R,P) is performed, see the toggle below)
- (b9517ad) Fixed a bug in ReorderCRP.m related to line-connectivity constraints. See Test_NSC_LineConstraintsOrdering.m. Some other minor improvements to ReorderCRP.m have been included
- (b9517ad) Fixed a bug in GenerateWithSubcatalogs.m related to NSC.M changing for different subcatalogs (was potentially too long but should not have changed any results)
- (b9517ad) Fixed a bug in PMA_ParallelToggle.m related to pyversion execution on all workers
- (a7ac593) Fixed a bug PMA_GeneratePortsGraph.m when row vectors are provided for C and R
- (4dbc5b1) Fixed some bugs in suspension extra constraint functions (they are also a bit more efficient)
- (ca667b9) Fixed a bug in PMA_LabelColors when the number of vertices exceeded the number of colors available
- (13ed289) Fixed a bug in PMA_TreeGather created in the last commit
- (d0137f1) Fixed warning in PMA_EnumerateAlg_v10 mex creation
- (d73be8a) Fixed issue in PMA_TreeSaveGraphs.m when M is not large enough
- (d73be8a) Fixed issue in PMA_ConnectivityMatrix.m for different input A data types
- (d73be8a) Fixed issue in PMA_PortIsoFIlter.m when data type for M was not sufficient (not uint16)

**Changes**
- (b4a6f7e) Changed display functions in GenerateWithSubcatalogs.m to show more information
- (b4a6f7e) Changed RemovedColoredIsosPython.m to be more efficient (bins are now only indices, more efficient concatenation, and other general cleanups)
- (b4a6f7e) Changed ex_md161635_Suspension_Extra_Constraints.m to handle better labeling of 'p'-type components
- (034b843) Changed plot-related options by moving them into opts.plots
- (034b843) Changed default opts.plot.plotfun to 'matlab'
- (034b843) Changed many of the src/plot functions to be more efficient and reduce calls to external includes
- (034b843) Changed PMA_RemoveIsoColoredGraphsMatlab.m to be more consistent with the python implementation
- (034b843) Refactored parts of src/plot, src/iso, and src/tree
- (79a97bc) Changed the implementation of the simple checks in PMA_IsoBFS.m (much faster)
- (0b2e600) Changed how ParallelToogle.m works. It will no longer delete/create a parallel pool if one already exists with the correct number of workers
- (b9517ad) Changed what is printed to the command window with isomethod = 'none' is used to better convey that the graphs might not be unique. Also, made what is printed consistent between some of the methods
- (b9517ad) Changed the implementation of PMA_RemovedStranded.m (computation time decreased by 3x or more in tested cases)
- (b9517ad) Changed the implementation of PMA_GeneratePortsGraph.m
- (b9517ad) Changed the implementation of PMA_ExpandPossibleAdj.m (now uses repelem)
- (b9517ad) Changed PMA_ConnectivityMatrix to use logical
- (b9517ad) Refactored parts of src, src/nsc, src/tree, and src/iso (combined TreeEnumerateGather and TreeExploreGather into single function PMA_TreeGather)
- (f5ef2b1) Changed the name of the main function to PMA_UniqueFeasibleGraphs.m from UniqueUsefulGraphs.m
- (f5ef2b1) Removed code from /src/pm/ containing functions found in MFX 52301 (now downloaded in the install file). Some function names have changed
- (f5ef2b1) Changed implementation of PMA_SortAsPerfectMatching (now about 2x faster)
- (f5ef2b1) Refactored functions in /src/, src/nsc/, src/tree/
- (f5ef2b1) Changed README.md with new references and other changes
- (a7ac593) Move NSC checks to a separate function named PMA_CheckNSCFeasibility.m
- (a7ac593) Changed unusefulFlag to feasibleFlag for declaring a graph infeasible
- (a7ac593) Improved the efficiency of some parts of PMA_GenerateFeasibleGraphs.m
- (5620d6e) Updated mex files for tree_v1 and tree_v8
- (bea0de7) Changed changem.m to PMA_changem.m to remove a toolbox dependency
- (ca667b9) Changed PMA_PortIsoFilter to retain the original ordering of the graphs (seems to help with reducing the number of isomorphism checks)
- (ca667b9) Changed PMA_TreeSaveGraphs and other functions to no longer require dispstat. This dependency has been removed from INSTALL_PMA_Project.
- (d0137f1) Changed the internal names of the enumeration algorithms (e.g., PMA_EnumerateAlg1 -> PMA_EnumerationAlg_v1)
- (d0137f1) Changed the ordering of the inputs for the enumeration algorithms for more consistency
- (d0137f1) Changed PMA_PlotTreeEnumerate to show what edge was added, sort the tree graph, and other improvements (analysis versions updated to provide this information)
- (d0137f1) Changed PMA_DefaultOpts and PMA_DefaultNSC to set the required data type for a number of options
- (d73be8a) Removed extra white space in a number of files

**Features**
- (b4a6f7e) Added more simple checks to RemovedColoredIsosPython.m (two isomorphic graphs must have the same degree and triangle distributions). Potentially will include more simple checks.
  - Using ex_md161635_CaseStudy2 with python iso checking: new = 0.20 s vs. v8_mex = 0.85 s; 4.3x improvement!
- (b4a6f7e) Added TreeEnumerateCreatev10.m which is a breadth-first search implementation of v8. This new method should be considered under development. At each level, you can optionally perform for port-type and/or full isomorphism checking (the primary motivation for using BFS). Port-type checking is enabled by default as it is faster, while the full checks are disabled as they are generally quite slow. No mex version is included as it was currently found to be slower.
  - Using the suspension example with the enhancements: v10 = 186 s vs. v8_mex = 243 s; 1.3x improvement!
- (b4a6f7e) Added PMA_PlotMatlab2018b.m to take advantage of graph plotting features of r2018b
- (034b843) Added optional replicate numbers in plots (see opts.plots.labelnumflag)
- (79a97bc) Added function that determines the connected components
- (0b2e600) Added the ability to not use the sort function ReorderCRP.m
- (b9517ad) Added stochastic versions of v1, v8, and v10 tree algorithms. Removed old implementations
- (f5ef2b1) Added legacy function wrappers for UniqueUsefulGraphs and TreeSaveGraphs in /src/legacy/
- (a7ac593) Added lower bound calculation from JMD paper (Eqn. 12)
- (4dbc5b1) Added PMA_DetectCycle.m which checks if an undirected graph has a cycle (based on MFX 29438)
- (5620d6e) Added silent running feature to INSTALL_PMA_project.m
- (5620d6e) Added tree_v10_mex option (seems faster in some cases but more testing is needed)
- (bea0de7) Added a root .gitignore to ignore all folders in the project named /.private (and remove redundant gitignores) and all folders named/*_figs
- (bea0de7) Added some basic graph enumeration examples (perfect matchings, permutations, 1 cycle graphs, labeled-rooted skinny-tree forests)
- (bea0de7) Added color library feature in PMA_LabelColors.m (change the color library with opts.plots.colorlib). The default now always colors all labels
- (ca667b9) Added coder scripts to generate the mex files for different algorithms in /optional/mex/. Mex files are no longer included in the repository; they are automatically generated when INSTALL_PMA_Project is run
- (ca667b9) Added some additional checking to PMA_SortAsPerfectMatching to handle different cases and provide an error message if the input data does not represent a perfect matching
- (ca667b9) Added two additional simple graph examples: unlabeled trivalent connected graphs with 2n vertices and unlabeled-rooted skinny-tree forests on n vertices
- (13ed289) Added new enhancement termed touched vertex promotion. During the enumeration process, when a vertex has at least one edge, it is termed "touched". Touched vertices are now promoted in the list of available edges for selection as the initial vertex in a new edge over vertices that have not been touched. This enhancement still covers the desired graph structure space because simply rearranging the vertices in the graph generation process produces the same graph structure space. The potential advantage is reducing the number of graphs generated. It has been observed that 1) we want to arrive at graphs that are infeasible earlier in the generation process and 2) we want to select vertices that generate fewer branches (feasible edges) earlier in the generation process. This enhancement is a heuristic that tries to help with both of these observations. Therefore, in some cases, the inclusion of this enhancement has reduced instances of infeasible and isomorphic graphs. Additional analysis is needed. Two versions are included based on depth-first and breadth-first search methods. The algorithm for tree_v11DFS is based on tree_v8 with the touched vertex enhancement. The algorithm for tree_v11BFS is based on tree_v10 with the touched vertex enhancement.
- (13ed289) Added mex creation functions for the new algorithms
- (d0137f1) Added analysis functions for the remaining algorithms (tree_v10, tree_v11DFS, and tree_v11BFS)
- (d0137f1) Added exposed options for the BFS algorithms (see PMA_DefaultOpts)
- (d0137f1) Added a test function that runs all the algorithms (see PMA_TEST_Algorithms)
- (d73be8a) Added networkx check in INSTALL_PMA_project.m (not yet available)
