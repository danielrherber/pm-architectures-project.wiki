This release includes XXXX. The release is based on commit XXXXXX.

The major fixes, changes, and features include:

Fixes
- A

Changes
- B

Features
- C


**Fixes**
- Fixed some formatting in DefaultNSC.m and DefaultOpts.m (f249f35) (7d8c14d)
- Fixed comments in many of the files in /structured (f249f35)
- Fixed Structured_ShrinkLabel.m to handle more varied labels (f249f35)

**Changes**
- Changed the code structure in /structured. Reduced the number of functions and made it easier to maintain (f249f35)
- Changed Structured_DefaultOpts.m so that opts.structured.simplecheck is never used due to bugs in the simple check implementation (f249f35)

**Features**
- Added ability to define structured components with NSC.S in UniqueUsefulGraphs.m (f249f35)
- Added ex_Structured_Example1.m as a simple example with structured components (f249f35)
- Added README.md file for /structured folder (f249f35)
- Added additional simple checks to RemovedColoredIsosMatlab.m (and Python). A large reduction in isomorphism checking time in some cases. (f249f35)
