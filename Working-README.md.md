This release includes XXXX. The release is based on commit XXXXXX.

The major fixes, changes, and features include:

**Fixes**
- Fixed some formatting in DefaultNSC.m and DefaultOpts.m (f249f35)
- Fixed comments in many of the files in /structured (f249f35)
- Fixed Structured_ShrinkLabel.m to handle more varied labels (f249f35)
- Fixed bug in detectiso_func4.py for graphs with multiple edges (633f778)
- Fixed ```brew link --overwrite python3``` in PythonIsoSetup.md (633f778)
- Fixed a bug that occurred with r2015b with the circshift command in TreeEnumerateCreatev8 (fdcd683)

**Changes**
- Changed the code structure in /structured. Reduced the number of functions and made it easier to maintain (f249f35)
- Changed Structured_DefaultOpts.m so that opts.structured.simplecheck is never used due to bugs in the simple check implementation (f249f35)
- Changed parts of the main README.md (633f778)
- Changed plotTreeEnumerate.m for the new inputs and updated style (633f778)
- Changed TreeEnumerateCreatev1Analysis.m for the new inputs (633f778)

**Features**
- Added ability to define structured components with NSC.S in UniqueUsefulGraphs.m (f249f35)
- Added ex_Structured_Example1.m as a simple example with structured components (f249f35)
- Added README.md file for /structured folder (f249f35)
- Added additional simple checks to RemovedColoredIsosMatlab.m (and Python). A large reduction in isomorphism checking time in some cases. (f249f35)
- Added Structured components patch (cb4c1f1)
- Added TreeEnumerateCreatev8Analysis.m (633f778)
- Added documentation for installing python and igraph on Mac and Linux systems (fdcd683)