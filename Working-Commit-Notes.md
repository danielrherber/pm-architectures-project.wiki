WARNING: Incomplete commit; do not use. See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed (finally) issues with checking isomorphisms for labeled multigraphs for py-igraph and matlab options. See PMA_TEST_MultigraphIsomorphism.m test the fix.

Changes
- Changed PMA_ParallelToggle.m to allow more ways to control parallel pool creation (see PMA_TEST_ParallelToggle.m)
- Changed how labeled graph isomorphisms are checked 
  - PMA_RemoveIsoColoredGraphs -> PMA_RemoveIsoLabeledGraphs (but legacy call is still possible)
  - Combined matlab and python versions (but legacy calls are still possible)
- Removed extra white space in a number of files

Features
- Added additional options to PMA_DefaultOpts.m
- Added py-networkx option for check labeled graph isomorphisms (see detectiso_networkx.py). Still does not work with multigraphs