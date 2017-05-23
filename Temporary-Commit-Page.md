See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed data type for id and B in TreeEnumerateGather when empty

Changes
- Changed implementation of SortAsPerfectMatching (also changes in TreeEnumerateGather)
- Changed implementation of InversePerfectMatchings (also changes in TreeEnumerateGather)

Features
- Added opts.subcatalogfun for custom filtering of subcatalogs (see GenerateWithSubcatalogs and DefaultOpts)
- Added win64 mex versions for tree_v1 and tree_v8. Initial tests indicate up to x10 performance increase. Cannot print the current amount of graphs generated.