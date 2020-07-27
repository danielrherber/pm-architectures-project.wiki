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

