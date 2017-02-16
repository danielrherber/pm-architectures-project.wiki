See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed 

Changes
- Changes to the main README.md
- __pycache__ folder contents will no longer be synced (contained .pyc files)

Features
- Added the adjacency matrix with multiple edges possible between components to the output structure.
  - The field is Am (i.e., FinalGraphs{1}.Am. 
  - This is related to the adjacency matrix field A by: (Am ~= 0) = A
