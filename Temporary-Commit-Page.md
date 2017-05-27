See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed bug in plotDesign
- Fixed bug in RemovedStranded where NSC.M and NSC.counts were not updated
- Fixed bug in ExpandPossibleAdj where the diagonal logical was NOR instead of NAND
- Fixed bug in GenerateFeasibleGraphs where ports.NSC.counts was used instead of pp.NSC.counts

Changes
- Changed both tree algorithms to no longer check the length of E2 when saving (it should always be the correct length if it reaches the if statement)

Features
- Added parallelization of python isomorphism checking method! (only utilized with subcatalogs at the moment)
- Added ParallelToggle function to create the proper parallel pool for the project (also added to DefaultOpts)
- Added new implementation of the suspension example in MD-16-1635 (much faster than previous example)

