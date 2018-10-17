See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed bug in InitialPortIsoFilter.m and slightly improved the efficiency

- Fixed (need to) bug in ReorderCRP 

Changes
- Changed display functions in GenerateWithSubcatalogs.m to show more information
- Changed RemovedColoredIsosPython.m to be more efficient (bins are now only indices, more efficient concatenation, and other general cleanups)
- Changed ex_md161635_Suspension_Extra_Constraints.m to handle better labeling of 'p'-type components

Features
- Added more simple checks to RemovedColoredIsosPython.m (two isomorphic graphs must have the same degree and triangle distributions). Potentially will include more simple checks.
  - Using ex_md161635_CaseStudy2 with python iso checking: new = 0.20 s vs. v8_mex = 0.85 s; 4.3x improvement!
- Added TreeEnumerateCreatev10.m which is a breadth-first search implementation of v8. This new method should be considered under development. At each level, you can optionally perform for port-type and/or full isomorphism checking (the primary motivation for using BFS). Port-type checking is enabled by default as it is faster, while the full checks are disabled as they are generally quite slow. No mex version is included as it was currently found to be slower.
  - Using the suspension example with the enhancements: v10 = 186 s vs. v8_mex = 243 s ; 1.3x improvement!
- Added PMA_PlotMatlab2018b.m to take advantage of graph plotting features of r2018b






