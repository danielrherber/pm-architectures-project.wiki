Structured Components Release v3.0

This release includes the ability to enumerate problems where the graphs of interest contain [structured components](https://github.com/danielrherber/pm-architectures-project/blob/master/src/structured/README.md). The release is based on commit XXXXXX.

The major fixes, changes, and features include:

**Fixes**
- Fixed a bug that occurred in r2015b with the circshift command in TreeEnumerateCreatev8 (fdcd683)
- Fixed issue in RemovedColoredIsosPython where two colored listed were reported as different but were actually the same (3e37761)
- Fixed issue in GenerateWithSubcatalogs where an error occurs when no feasible graphs were found (3e37761)
- Fixed bugs in plotDesign.m, RemovedStranded.m, ExpandPossibleAdj.m, GenerateFeasibleGraphs.m, CreateBMatrix.m, and GenerateWithSubcatalogs.m (76b6f9d)

**Changes**
- Changed plotTreeEnumerate.m and TreeEnumerateCreatev1Analysis.m or the new inputs and updated style (633f778)
- Changed the outputs from RemovedColoredIsosPython and RemovedColoredIsosMatlab to be the same (removed method-specific fields) (3e37761)

**Features**
- Added ability to handle graphs with structured components (cb4c1f1)
   - Added ability to define structured components with NSC.S in UniqueUsefulGraphs.m (f249f35)
- Added additional simple checks to RemovedColoredIsosMatlab.m (and Python). A large reduction in isomorphism checking time in some cases. (f249f35)
- Added line-connectivity constraint checks (76b6f9d)
- Added consistent ordering to the outputted graphs. See Test_ConsistentOrdering. (3e37761)
- Added parallelization of python isomorphism checking method! (only utilized with subcatalogs) (76b6f9d)
- Added new implementation of the suspension example in MD-16-1635 (much faster than the previous example) (76b6f9d)