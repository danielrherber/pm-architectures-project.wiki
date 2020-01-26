 WARNING: Incomplete commit; do not use. See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed bug in PMA_PlotMatlab.m and PMA_PlotMatlab2018b.m when the graph has more than 10 replicates

Changes
- Changed the plot style in PMA_PlotTreeEnumerate.m
- Cleaned up some of the test functions

Features 
- Added the ability to record infeasible branches in *_analysis.m functions (reports how many branches were possible)
- Added PMA_FixParentPointers.m to fix the parent vector in tree graphs
