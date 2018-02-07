This release includes XXXX. The release is based on commit XXXXXX.

The major fixes, changes, and features include:

Fixes
- A

Changes
- B

Features
- C


Fixes
- Fixed some formatting in DefaultNSC.m and DefaultOpts.m (44b52a)
- Fixed comments in many of the files in /structured (44b52a)
- Fixed Structured_ShrinkLabel.m to handle more varied labels (44b52a)

Changes
- Changed the code structure in /structured. Reduced the number of functions and made it easier to maintain (44b52a)
- Changed Structured_DefaultOpts.m so that opts.structured.simplecheck is never used due to bugs in the simple check implementation (44b52a)

Features
- Added ability to define structured components with NSC.S in UniqueUsefulGraphs.m (44b52a)
- Added ex_Structured_Example1.m as a simple example with structured components (44b52a)
- Added README.md file for /structured folder (44b52a)
- Added additional simple checks to RemovedColoredIsosMatlab.m (and Python). A large reduction in isomorphism checking time in some cases. (44b52a)
