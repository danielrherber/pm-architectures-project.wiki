This release includes XXXX. The release is based on commit XXXXXX.

The major fixes, changes, and features include:

**Fixes**
- Fixed a bug that occurred with r2015b with the circshift command in TreeEnumerateCreatev8 (fdcd683)
- Fixed issue in RemovedColoredIsosPython where two colored listed were reported as different but were actually the same (3e37761)
- Fixed issue in GenerateWithSubcatalogs where an error occurs when no feasible graphs were found (it now returns an empty value) (3e37761)
- Fixed bugs in plotDesign.m, RemovedStranded.m, ExpandPossibleAdj.m, GenerateFeasibleGraphs.m, CreateBMatrix.m, and GenerateWithSubcatalogs.m (76b6f9d)

**Changes**
- Changed plotTreeEnumerate.m for the new inputs and updated style (633f778)
- Changed TreeEnumerateCreatev1Analysis.m for the new inputs (633f778)
- Changed the outputs from RemovedColoredIsosPython and RemovedColoredIsosMatlab to be the same (removed method-specific fields) (3e37761)

**Features**
- Added ability to define structured components with NSC.S in UniqueUsefulGraphs.m (f249f35)
- Added ex_Structured_Example1.m as a simple example with structured components (f249f35)
- Added additional simple checks to RemovedColoredIsosMatlab.m (and Python). A large reduction in isomorphism checking time in some cases. (f249f35)
- Added Structured components patch (cb4c1f1)
- Added consistent ordering to the outputted graphs. If C was initially [B,D,A], then the labels will always be in this order regardless of the sorting done with ReorderCRP. Changes in ReorderCRP, GenerateFeasibleGraphs, and any file that calls GenerateFeasibleGraphs. See Test_ConsistentOrdering. (3e37761)
- Added parallelization of python isomorphism checking method! (only utilized with subcatalogs at the moment) (76b6f9d)
- Added line-connectivity constraint checks (76b6f9d)
- Added new implementation of the suspension example in MD-16-1635 (much faster than previous example) (76b6f9d)


X - Changed the code structure in /structured. Reduced the number of functions and made it easier to maintain (f249f35)
X - Changed Structured_DefaultOpts.m so that opts.structured.simplecheck is never used due to bugs in the simple check implementation (f249f35)
X - Changed parts of the main README.md (633f778)
X - Fixed bug in plotDesign (76b6f9d)
X - Fixed bug in RemovedStranded where NSC.M and NSC.counts were not updated (76b6f9d)
X - Fixed bug in ExpandPossibleAdj where the diagonal logical was NOR instead of NAND (76b6f9d)
X - Fixed bug in GenerateFeasibleGraphs where ports.NSC.counts was used instead of pp.NSC.counts (76b6f9d)
X - Fixed bug in CreateBMatrix where loops enhancement was used and input matrix was made symmetric (76b6f9d)
X - Fixed bug in GenerateWithSubcatalogs where flags were not properly updated (76b6f9d)
X - Fixed some formatting in DefaultNSC.m and DefaultOpts.m (f249f35)
X - Fixed comments in many of the files in /structured (f249f35)
X - Fixed Structured_ShrinkLabel.m to handle more varied labels (f249f35)
X - Fixed bug in detectiso_func4.py for graphs with multiple edges (633f778)
X - Fixed ```brew link --overwrite python3``` in PythonIsoSetup.md (633f778)
X - Changed both tree algorithms to no longer check the length of E2 when saving (it should always be the correct length if it reaches the if statement) (76b6f9d)
X - Changed RemovedColoredIsosPython to be slightly more efficient (76b6f9d)
X - Added README.md file for /structured folder (f249f35)
X - Added TreeEnumerateCreatev8Analysis.m (633f778)
X - Added ParallelToggle function to create the proper parallel pool for the project (also added to DefaultOpts) (76b6f9d)
X - Added documentation for installing python and igraph on Mac and Linux systems (fdcd683)