Release vX

This release includes . The release is based on commit .

- New graph enumeration algorithms
  - Added v10 algorithm which is a breadth-first search implementation of v8 (b4a6f7e, 79a97bc)
  - Added v11 algorithms based touched vertex promotion enhancement (13ed289, 6d57b60)
  - Added v12 algorithms which utilize ```NSC.multiedgeA``` to limit the number of multiedges and loops during the graph generation process (b1bcedd)
  - Updated analysis versions (d0137f1, 74c8524, 085aab7)
  - Updated stochastic versions (b9517ad, 6913b24)
- Major improvements, fixes, and additional features to the labeled graph isomorphism checking methods
  - Additional simple graph invariant checks and improved implementations (b4a6f7e, 79a97bc, 085aab7, 034b843, 5091d6b)
  - Fixed issue with checking isomorphisms for labeled multigraphs (1c84354, 41f5429)
  - Added ```py-networkx``` option but is not generally faster than ```py-igraph``` (1c84354, d73be8a)
- Major improvements, fixes, and additional features for subcatalog specification and generation
  - Added v1 subcatalog generation method (6d57b60)
     - Allows for ```P.min``` and ```P.max``` fields to be specified
     - Additional NSCs on the subcatalogs can be enforced
  - Added v2 subcatalog generation method which allows for linear penalty and linear satisfaction constraints (085aab7, 5091d6b)
  - Both graph generation and isomorphism checking for each subcatalog is now done with the job (6d57b60)
  - Subcatalogs are now sorted by the total number of ports to reduce average total computation time (6d57b60)
  - Additional custom subcatalog constraints for specific graph classes (6d57b60, 085aab7, 085aab7)
  - Bug fixes (5091d6b, b1bcedd)
- New plotting features, changes, and fixes
  - Added color library feature in PMA_LabelColors.m (bea0de7) and custom coloring function (41f5429)
  - Added optional randomizer to the ordering of the graphs in the plot function (b1bcedd)
  - Added optional replicate numbers in plots (034b843)
  - Changed PMA_PlotTreeEnumerate to show what edge was added, sort the tree graph, and other improvements (d0137f1)
  - Changed default ```opts.plot.plotfun``` to ```matlab``` (034b843)
  - Bug fixes (ca667b9, 74c8524) 
- New examples
  - Added many OEIS examples with a standardized method for evaluating them (41f5429, 8d74a09, 085aab7, b1bcedd, 5091d6b, 58151e1, bea0de7, ca667b9)
  - Added patterns examples (a9149cb)
- Dependency updates
  - Added MFX 68575 which includes a faster implementation of base2dec (58151e1) 
  - Added MFX 52301 for some perfect matching fucntions (f5ef2b1)
  - Removed MFX 44673 (ca667b9)
  - Added PMA_changem.m to remove a toolbox dependency (bea0de7)
- Mex files for the different tree algorithms are now generated during installation (ca667b9, 5620d6e, 58151e1, 13ed289)
- Changed PMA_ParallelToggle.m to allow more ways to control parallel pool creation (1c84354, 0b2e600, b9517ad, b1bcedd)
- Fixed bug in PMA_SortAsPerfectMatching.m where the data type was too small (int8 -> int16). However, some previous (old) examples run out of memory (085aab7)
- Fixed issue in PMA_TreeSaveGraphs.m when M is not large enough (d73be8a) 

- Performance improvements to many subfunctions (41f5429, 58151e1, a9149cb, f5ef2b1, b9517ad, b1bcedd, 4dbc5b1, a7ac593)
- New helper functions for connected components (79a97bc), cycle detection (4dbc5b1), parent pointers (74c8524)


- Updates to NSCs
  - Moved NSC checks to a separate function named PMA_CheckNSCFeasibility.m (a7ac593, 6d57b60)
  - Added PMA_Check4PathWithIntermediate.m which checks if there exists a path between a defined start and end node that contains a specified intermediate node (b1bcedd)
  - Bug fixes (0b2e600, b9517ad, b4a6f7e, d73be8a, 8326d71, e84b2e1)


***

**Fixes**
- (a7ac593) Fixed a bug PMA_GeneratePortsGraph.m when row vectors are provided for C and R
- (13ed289) Fixed a bug in PMA_TreeGather created in the last commit
- (d73be8a) Fixed issue in PMA_ConnectivityMatrix.m for different input A data types
- (8326d71) Fixed bug with overloaded assert.m in MFX 10922 by deleting it in INSTALL_PMA_project.m

- (b1bcedd) Fixed bug in INSTALL_PMA_project.m by readding contents after file deletion (assert.m)

- (5091d6b) Fixed issues in some OEIS sequences when n was small

**Changes**
- (ca667b9) Changed PMA_PortIsoFilter to retain the original ordering of the graphs (seems to help with reducing the number of isomorphism checks)
- (d0137f1) Changed the ordering of the inputs for the enumeration algorithms for more consistency
- (1c84354) Changed how labeled graph isomorphisms are checked
  - PMA_RemoveIsoColoredGraphs.m -> PMA_RemoveIsoLabeledGraphs.m (but legacy call is still possible)
  - Combined matlab and python versions (but legacy calls are still possible)
  - Combined PMA_IsoBFS.m with PMA_RemoveIsoLabeledGraphs.m
  - Many additional simple checks in PMA_RemoveIsoLabeledGraphs.m that improve execution time
- (6d57b60) Changed how NSC.loops works (you now can specify if loops are allowed or not without it being overwritten in PMA_ExpandPossibleAdj.m)
- (6d57b60) Changed NSC.counts -> NSC.simple
- (6d57b60) Changed PMA_DefaultNSC.m to handle new NSCs and now potentially modifies (L,P,R)
- (b1bcedd) Changed the names of some of the NSC fields
  - NSC.bounds.Nr -> NSC.Nr
  - NSC.bounds.Np -> NSC.Np
  - NSC.Bind -> NSC.lineTriple
  - NSC.A -> NSC.directA
  - opts.subcatalogfun -> NSC.userCatalogNSC
  - opts.customfun -> NSC.userGraphNSC
- (b780435) Updated structured graph code
  - Examples work again but not all methods seem to be working
  - Using the prefix PMA_STRUCT_* for the files associated with generating structured graphs
  - Enabled better parallel computing and a display function in PMA_STRUCT_UniqueUsefulGraphs.m

**Features**
- (ca667b9) Added some additional checking to PMA_SortAsPerfectMatching to handle different cases and provide an error message if the input data does not represent a perfect matching
- (d0137f1) Added a test function that runs all the algorithms (see PMA_TEST_Algorithms)
- (085aab7) Added in code to help with counting the number of generated and feasible graphs in PMA_GenerateFeasibleGraphs.m
- (58151e1) Added PMA_UpdateLn.m which updates Ln from L if any Graphs.Ln is nan (i.e., L changed). Faster than the previous method that updated Ln whenever L changed


***

Considered

- (41f5429) Added OEIS A000598 and A032279
- (8d74a09) Added a number of OEIS examples to /examples/oeis/ (also moved all examples from /examples/basic/)
- (085aab7) Added OEIS examples A001190 and A008277
- (b1bcedd) Added A108246, A134818, and A289158 to /examples/oeis/
- (5091d6b) Added OEIS examples A000029, A060542, and A306334
- (5091d6b) Added test function PMA_TEST_OEIS.m that tests OEIS examples in a standardized form (useful for testing most of the methods all at once). All OEIS examples have been converted to the appropriate standardized form.
- (58151e1) Changed PMA_TEST_OEIS.m to allow for opts as an optional input (see PMA_EX_OEIScommon.m) to the OEIS examples and make it easier to store the results
- (034b843) Changed many of the src/plot functions to be more efficient and reduce calls to external includes
- (bea0de7) Added color library feature in PMA_LabelColors.m (change the color library with opts.plots.colorlib). The default now always colors all labels
- (d0137f1) Changed PMA_DefaultOpts and PMA_DefaultNSC to set the required data type for a number of options
- (d73be8a) Removed extra white space in a number of files
- (5620d6e) Added silent running feature to INSTALL_PMA_project.m
- (f5ef2b1) Refactored functions in /src/, src/nsc/, src/tree/
- (f5ef2b1) Changed README.md with new references and other changes
- (41f5429) Changed the ordering of some checks in PMA_DefaultNSC.m
- (41f5429) Renamed PMA_ChangeFolder.m to PMA_Change2PythonFolder.m
- (b4a6f7e) Changed RemovedColoredIsosPython.m to be more efficient (bins are now only indices, more efficient concatenation, and other general cleanups)
- (79a97bc) Changed the implementation of the simple checks in PMA_IsoBFS.m (much faster)
- (085aab7) Added label-shifted spectrum graph invariant check to PMA_RemoveIsoLabeledGraphs.m. In most cases, this filters out all unnecessary graph isomorphism checks and substantially reduces overall computation time
- (1c84354) Added py-networkx option for check labeled graph isomorphisms (see detectiso_networkx.py). Still does not work with multigraphs
- (1c84354) Fixed (finally) issues with checking isomorphisms for labeled multigraphs for py-igraph and matlab options. See PMA_TEST_MultigraphIsomorphism.m test the fix.
- (034b843) Fixed issue slowing down the python iso checking function using PMA_ChangeFolder.m
- (41f5429) Added PMA_TEST_MultigraphIsomorphism.m to help test for labeled multigraph isomorphism issues
- (b4a6f7e) Added more simple checks to RemovedColoredIsosPython.m (two isomorphic graphs must have the same degree and triangle distributions). Potentially will include more simple checks.
- (58151e1) Updated PythonIsoSetup.md
- (a9149cb) Updated file names for some of the idetc201660212 and md161635 examples
- (1c84354) Removed extra white space in a number of files
- (74c8524) Changed the plot style in PMA_PlotTreeEnumerate.m
- (74c8524) Cleaned up some of the functions in /tests/
- (a8f92bb) Added footer image
- (41f5429) Added custom label coloring function option to PMA_LabelColors.m
- (f5ef2b1) Added legacy function wrappers for UniqueUsefulGraphs and TreeSaveGraphs in /src/legacy/
- (a7ac593) Added lower bound calculation from JMD paper (Eqn. 12)
  - Using ex_md161635_CaseStudy2 with python iso checking: new = 0.20 s vs. v8_mex = 0.85 s; 4.3x improvement!
- (085aab7) Changed elements of the plot style in PMA_PlotTreeEnumerate.m
- (085aab7) Removed triangles graph invariant because it was slow and not very helpful (see label-shifted spectrum below)
- (d0137f1) Fixed warning in PMA_EnumerateAlg_v10 mex creation
- (58151e1) Added mex option for tree_v12DFS (including coder and test files)
- (5620d6e) Updated mex files for tree_v1 and tree_v8
- (ca667b9) Added coder scripts to generate the mex files for different algorithms in /optional/mex/. Mex files are no longer included in the repository; they are automatically generated when INSTALL_PMA_Project is run
- (5620d6e) Added tree_v10_mex option (seems faster in some cases but more testing is needed)
- (13ed289) Added mex creation functions for the new algorithms
- (8326d71) Added additional example to INSTALL_PMA_project.m
- (a7ac593) Changed unusefulFlag to feasibleFlag for declaring a graph infeasible
- (58151e1) Added new dependency MFX 68575 which includes a faster implementation of base2dec
- (f5ef2b1) Removed code from /src/pm/ containing functions found in MFX 52301 (now downloaded in the install file). Some function names have changed
- (a9149cb) Added patterns examples in \examples\patterns
- (b9517ad) Refactored parts of src, src/nsc, src/tree, and src/iso (combined TreeEnumerateGather and TreeExploreGather into single function PMA_TreeGather)
- (bea0de7) Added a root .gitignore to ignore all folders in the project named /.private (and remove redundant gitignores) and all folders named/*_figs
- (bea0de7) Added some basic graph enumeration examples (perfect matchings, permutations, 1 cycle graphs, labeled-rooted skinny-tree forests)
- (d0137f1) Changed the internal names of the enumeration algorithms (e.g., PMA_EnumerateAlg1 -> PMA_EnumerationAlg_v1)
- (d73be8a) Added networkx check in INSTALL_PMA_project.m (not yet available)
- (6913b24) Fixed a minor issue in PMA_TreeSaveGraphs.m where extra preallocation was used
- (b1bcedd) Added initial implementation of tree_v12DFS. Utilizes NSC.multiedgeA to limit the number of multiedges and loops during the graph generation process.
- (034b843) Changed default opts.plot.plotfun to 'matlab'
- (8326d71) Changed README.md
- (41f5429) Moved some general utility functions to /src/utilities/
- (ca667b9) Added two additional simple graph examples: unlabeled trivalent connected graphs with 2n vertices and unlabeled-rooted skinny-tree forests on n vertices
- (ca667b9) Fixed a bug in PMA_LabelColors when the number of vertices exceeded the number of colors available
- (74c8524) Fixed bug in PMA_PlotMatlab.m and PMA_PlotMatlab2018b.m when the graph has more than 10 replicates
- (034b843) Refactored parts of src/plot, src/iso, and src/tree
- (b4a6f7e) Added PMA_PlotMatlab2018b.m to take advantage of graph plotting features of r2018b
- (d0137f1) Changed PMA_PlotTreeEnumerate to show what edge was added, sort the tree graph, and other improvements (analysis versions updated to provide this information)
- (b1bcedd) Added optional randomizer to the ordering of the graphs in the plot function (use opts.plots.randomize = true)
- (034b843) Added optional replicate numbers in plots (see opts.plots.labelnumflag)
- (a9149cb) Improved the case when a subcatalog has zero ports (tests indicate 2.4x improvement)
- (b780435) Changed formatting, indentation, and trailing spaces in many files
- (41f5429) Improvements to PMA_PadCatRowVectors.m, PMA_ConnCompBins.m, and PMA_BinBasedSorting.m
- (41f5429) Improvements to PMA_RemovedStranded.m using PMA_ConnCompBins.m
- (58151e1) Minor improvements to PMAex_md161635_suspensionConstraints.m
- (f5ef2b1) Changed implementation of PMA_SortAsPerfectMatching (now about 2x faster)
- (b9517ad) Changed the implementation of PMA_RemovedStranded.m (computation time decreased by 3x or more in tested cases)
- (a9149cb) Updated main README
  - Updated references, including the new IDETC 2020 paper describing many enhancements
  - Added links for the dependencies
  - Fixed image
- (b1bcedd) Improved PMAex_md161635_suspensionConstraints.m
- (b9517ad) Changed the implementation of PMA_GeneratePortsGraph.m
- (b9517ad) Changed the implementation of PMA_ExpandPossibleAdj.m (now uses repelem)
- (4dbc5b1) Fixed some bugs in suspension extra constraint functions (they are also a bit more efficient)
- (6d57b60) Added v11 algorithms that implement the touched vertex promotion enhancement. From now on, all new graph generation algorithms will come in DFS and BFS forms in the same directory.
- (13ed289) Added new enhancement termed touched vertex promotion. During the enumeration process, when a vertex has at least one edge, it is termed "touched". Touched vertices are now promoted in the list of available edges for selection as the initial vertex in a new edge over vertices that have not been touched. This enhancement still covers the desired graph structure space because simply rearranging the vertices in the graph generation process produces the same graph structure space. The potential advantage is reducing the number of graphs generated. It has been observed that 1) we want to arrive at graphs that are infeasible earlier in the generation process and 2) we want to select vertices that generate fewer branches (feasible edges) earlier in the generation process. This enhancement is a heuristic that tries to help with both of these observations. Therefore, in some cases, the inclusion of this enhancement has reduced instances of infeasible and isomorphic graphs. Additional analysis is needed. Two versions are included based on depth-first and breadth-first search methods. The algorithm for tree_v11DFS is based on tree_v8 with the touched vertex enhancement. The algorithm for tree_v11BFS is based on tree_v10 with the touched vertex enhancement.
- (1c84354) Changed PMA_ParallelToggle.m to allow more ways to control parallel pool creation (see PMA_TEST_ParallelToggle.m)
- (41f5429) Removed all dependence on PMA_IsoBFS.m (now PMA_RemoveIsoLabeledGraphs.m)
- (41f5429) Renamed closeallbio to PMA_closeallbio (although closeallbio still works)
- (58151e1) Added version numbers for the python dependencies in the INSTALL_PMA_project.m
- (0b2e600) Added the ability to not use the sort function ReorderCRP.m
- (085aab7) Fixed bug in the analysis version of BFS enumeration algorithms where a variable value was being overwritten
- (085aab7) Fixed bug in INSTALL_PMA_project.m and README.md (small filename issue)
- (0b2e600) Changed how ParallelToogle.m works. It will no longer delete/create a parallel pool if one already exists with the correct number of workers
- (b9517ad) Fixed a bug in PMA_ParallelToggle.m related to pyversion execution on all workers
- (a7ac593) Move NSC checks to a separate function named PMA_CheckNSCFeasibility.m
- (5091d6b) Changed implementation of PMA_RemoveIsoLabeledGraphs.m to precompute graph invariant comparisons using unique
- (b9517ad) Fixed a bug in GenerateWithSubcatalogs.m related to NSC.M changing for different subcatalogs (was potentially too long but should not have changed any results)
- (b4a6f7e) Changed display functions in GenerateWithSubcatalogs.m to show more information
- (5091d6b) Fixed issue when the subcatalog had no replicates but is still feasible in PMA_GenerateCandidateGraphs.m
- (b1bcedd) Fixed bug in PMA_GenerateWithSubcatalogs.m when a component type have replicates with different number of ports and the line-connectivity constraints where not update correctly (see PMA_ExtractLineConstraints.m for correct implementation)
- (6d57b60) Changed parts of PMA_GenerateWithSubcatalogs.m
  - Subcatalogs are sorted by total number of ports
  - Both graph generation and isomorphism checking for each subcatalog is done on the same job (previously all graphs generated then isomorphism checking)
- (5091d6b) Changed implementation of PMA_SubcatalogEnumerationAlg_v2.m to be faster
- (6d57b60) Added new subcatalog generation method (PMA_SubcatalogEnumerationAlg_v1.m)
  - Old method used ndgrid with no additional NSCs (other than a potential custom filter)
  - Allows for P.min and P.max fields to be specified
  - Additional NSC on the subcatalogs can be enforced
- (6d57b60) Added subcatalog checks for connected, simple graphs with no loops in PMA_ConnectedSubcatalogFilters.m (lower bound is the tree graph condition and upper bound applies the Erdos-Gallai theorem)
- (085aab7) Added PMA_SubcatalogEnumerationAlg_v2.m which allows for linear penalty and linear satisfaction constraints to be specified (see PMA_TEST_SubcatalogConstraints.m for a test function)
- (085aab7) Added an optional subcatalog check for the existence of a bipartite graph in PMA_BipartiteSubcatalogFilters.m
- (b1bcedd) Fixed a bug in PMA_ParallelToggle.m where the pool was recreated when it should not have been
- (bea0de7) Changed changem.m to PMA_changem.m to remove a toolbox dependency
- (1c84354) Added additional options to PMA_DefaultOpts.m
- (58151e1) Changed PMA_UniqueFeasibleGraphs.m to return opts as the second output
- (6d57b60) Changed PMA_CheckNSCFeasibility.m to be slightly more efficient
- (b9517ad) Changed what is printed to the command window with isomethod = 'none' is used to better convey that the graphs might not be unique. Also, made what is printed consistent between some of the methods
- (a7ac593) Improved the efficiency of some parts of PMA_GenerateFeasibleGraphs.m
- (085aab7) Split up PMA_ConnectedSubcatalogFilters.m into PMA_SimpleGraphFilter.m and PMA_TreeFilter.m because the subcatalog checks can be applied to different cases (connected vs. nonconnected simple graphs)
- (ca667b9) Changed PMA_TreeSaveGraphs and other functions to no longer require dispstat. This dependency has been removed from INSTALL_PMA_Project.
- (5091d6b) Added a banner and some toolbox checks to INSTALL_PMA_project.m
- (b4a6f7e) Changed ex_md161635_Suspension_Extra_Constraints.m to handle better labeling of 'p'-type components
- (034b843) Changed plot-related options by moving them into opts.plots
- (034b843) Changed PMA_RemoveIsoColoredGraphsMatlab.m to be more consistent with the python implementation
- (b9517ad) Changed PMA_ConnectivityMatrix to use logical
- (79a97bc) Added function that determines the connected components
- (4dbc5b1) Added PMA_DetectCycle.m which checks if an undirected graph has a cycle (based on MFX 29438)
- (74c8524) Added PMA_FixParentPointers.m to fix the parent vector in tree graphs
- (79a97bc) Fixed performance slowdown when the number of prealocated graph storage was exceeded in PMA_EnumerateAlg10.m
- (d0137f1) Added exposed options for the BFS algorithms (see PMA_DefaultOpts)
- (d0137f1) Added analysis functions for the remaining algorithms (tree_v10, tree_v11DFS, and tree_v11BFS)
- (74c8524) Added the ability to record infeasible branches in *_analysis.m functions (reports how many branches were possible)
- (085aab7) Added PMA_TreeAnalysis.m to help with the standardization of the analysis version of the enumeration algorithms
- (b9517ad) Added stochastic versions of v1, v8, and v10 tree algorithms. Removed old implementations
- (6913b24) Added an optional output argument to PMA_RemoveIsoLabeledGraphs.m which generates an array where for every input graph, an index is assigned for the corresponding unique graph (it can be itself). There will be only as many unique indices in isoGraphIdx as unique graphs in the input. See PMA_TEST_StochasticGraphs.m for how it can be used.
- (f5ef2b1) Changed the name of the main function to PMA_UniqueFeasibleGraphs.m from UniqueUsefulGraphs.m
- (0b2e600) Fixed bug in GenerateFeasibleGraphs.m where the sorted problem elements were used to create Bm instead of the original problem elements (still might be some bugs related to the line-connectivity constraints if sorting of (C,R,P) is performed, see the toggle below)
- (b9517ad) Fixed a bug in ReorderCRP.m related to line-connectivity constraints. See Test_NSC_LineConstraintsOrdering.m. Some other minor improvements to ReorderCRP.m have been included
- (b1bcedd) Added PMA_Check4PathWithIntermediate.m which checks if there exists a path between a defined start and end node that contains a specified intermediate node
- (b4a6f7e) Fixed bug in InitialPortIsoFilter.m and slightly improved the efficiency
- (d73be8a) Fixed issue in PMA_PortIsoFIlter.m when data type for M was not sufficient (not uint16)
- (8326d71) Fixed bug in PMA_CheckNSCFeasibility.m when loops are present with NSC.simple
- (e84b2e1) Fixed bug in PMA_DefaultNSC.m