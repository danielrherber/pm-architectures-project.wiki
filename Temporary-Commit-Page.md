See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed R and P inputs to allow for either column or row vector
- Fixed opts.algorithm default to be 'tree_v1' instead of unpublished 'tree_v4'

Changes
- Changed readme_image to .svg
- Changed opts.isomethod default to be 'Matlab' instead of 'Python'

Features
- Added Test_TreeAlgorithms.m which compares the number of unique, feasible graphs generated using two different generation methods
- Added an option to toggle saving the graphs to disk (opts.save)
