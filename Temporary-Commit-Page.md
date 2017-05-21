MAJOR FIX. See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed bug in the implementation of the saturated subgraphs enhancement from commit 7d8c14d. SavedGraphs should have been M (mandatory component vector) in some lines of TreeEnumerateCreatev8.m
- Fixed typo in README.md
- Fixed percentage complete display in iso-checking functions (rounding the percentage now)

Changes
- Changed plotDesignMatlab to show number of connections when multi-edges are present (and added a test)
- Changed MyColorValues (more colors added and many existing colors were changed)
- Changed install script to be consistent with MFX Submission Install Utilities (https://github.com/danielrherber/mfx-submission-install-utilities)
- Removed ConvertGraphs2Cell (wasn't actually removed in the previous commit)
- Moved ReorderCRP.m and GeneratePortsGraph.m to /nsc folder

Features
- Added