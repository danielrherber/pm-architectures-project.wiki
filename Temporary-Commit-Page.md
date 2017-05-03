See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed bug in ex_md161635_CaseStudy1 (the previous commit did not include this fix)

Changes
- Changed how NSC.counts works. Can now provide a boolean vector with the same length as P that indicates if individual component types should have a unique number of connections. You can still provide a single boolean 0 or 1 only.
  - Changed DefaultNSC.m (default is still no connections need to be unique)
  - Changed GenerateFeasibleGraphs.m (checks the NSC)
  - Changed GeneratePortsGraph.m (expands NSC.counts similar to NSC.M)
  - Changed ExpandPossibleAdj.m (updated the loops enhancement)
  - Changed TreeEnumerateCreatev8.m (updated multi-edges enhancement)
  - Changed TreeEnumerateGather.m (changed NSC.flag.Cflag to NSC.counts as input to tree_v8)
- Randomized the ordering of the subcatalogs in GenerateWithSubcatalogs.m
- Removed ConvertGraphs2Cell

Features
- Added