See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed a bug in ReorderCRP.m related to line-connectivity constraints. See Test_NSC_LineConstraintsOrdering.m. Some other minor improvements to ReorderCRP.m have been included
- Fixed a bug in GenerateWithSubcatalogs.m related to NSC.M changing for different subcatalogs (was potentially too long but should not have changed any results)

Changes
- Changed what is printed to the command window with isomethod = 'none' is used to better convey that the graphs might not be unique. Also, made what is printed consistent between some of the methods
- Changed the implementation of PMA_RemovedStranded.m (computation time decreased by 3x or more in tested cases)

Features
- Added