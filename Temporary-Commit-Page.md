See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed some formatting in DefaultNSC.m and DefaultOpts.m
- Fixed comments in many of the files in /structured
- Fixed Structured_ShrinkLabel.m to handle more varied labels

Changes
- Changed the code structure in /structured. Reduced the number of functions and made it easier to maintain
- Changed Structured_DefaultOpts.m so that opts.structured.simplecheck is never used due to bugs in the simple check implementation

Features
- Added ability to define structured components with NSC.S in UniqueUsefulGraphs.m
- Added ex_Structured_Example1.m as a simple example with structured components
- Added README.md file for /structured folder
- Added additional simple checks to RemovedColoredIsosMatlab.m (and Python). A large reduction in isomorphism checking time in some cases.

