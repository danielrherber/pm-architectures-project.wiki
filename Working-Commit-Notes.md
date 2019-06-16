See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed a bug in PMA_LabelColors when the number of vertices exceeded the number of colors available

Changes
- Changed PMA_PortIsoFilter to retain the original ordering of the graphs (seems to help with reducing the number of isomorphism checks)
- Changed PMA_TreeSaveGraphs to no longer require dispstat. Also, remove this from the dependencies in INSTALL_PMA_project

Features
- Added some additional checking to PMA_SortAsPerectMatching to handle different cases and provide an error message if the input data does not represent a perfect matching
- Add coder scripts to generate the mex files for different algorithms in /optional/mex/. Mex files are no longer included in the repository; they are automatically generated when INSTALL_PMA_Project is run.