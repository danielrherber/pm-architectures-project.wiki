Release vX

This release includes many changes from the previous version to the point that it is challenging to summarize.
Many of the changes are described in a recent conference paper [[PDF](https://www.engr.colostate.edu/%7Edrherber/files/Herber2020b.pdf)].
There have been many changes to the options (```opts```) and network structure constraint (```NSC```) structures so please see [PMA_DefaultOpts.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/PMA_DefaultOpts.m) and [PMA_DefaultNSC.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/PMA_DefaultNSC.m).
Reviewing the [Examples](https://github.com/danielrherber/pm-architectures-project/blob/master/examples/) may also be helpful.
The release is based on commit XXXXXXX.

### Summary of the Changes:
- New graph enumeration algorithms
  - Added v10 algorithm which is a breadth-first search implementation of v8 (b4a6f7e, 79a97bc)
  - Added v11 algorithms based touched vertex promotion enhancement (13ed289, 6d57b60)
  - Added v12 algorithms which utilize ```NSC.multiedgeA``` to limit the number of multiedges and loops during the graph generation process (b1bcedd)
  - Updated analysis versions (d0137f1, 74c8524, 085aab7)
  - Updated stochastic versions (b9517ad, 6913b24)
  - Fixed issue in [PMA_TreeSaveGraphs.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/tree/PMA_TreeSaveGraphs.m) when the number of preallocated graphs was not large enough (d73be8a) 
- Major improvements, fixes, and additional features to the labeled graph isomorphism checking methods
  - Now a single function combining the matlab and python versions as well as PMA_IsoBFS.m into [PMA_RemoveIsoLabeledGraphs.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/iso/PMA_RemoveIsoLabeledGraphs.m) (1c84354)
  - Additional simple graph invariant checks and improved implementations (b4a6f7e, 1c84354, 79a97bc, 085aab7, 034b843, 5091d6b)
  - Fixed issue with checking isomorphisms for labeled multigraphs (1c84354, 41f5429)
  - Added ```py-networkx``` option but is not generally faster than ```py-igraph``` (1c84354, d73be8a)
- Major improvements, fixes, and additional features for subcatalog specification and generation
  - Added v1 subcatalog generation method (6d57b60)
     - Allows for ```P.min``` and ```P.max``` fields to be specified
     - Additional NSCs on the subcatalogs can be enforced (see [PMA_DefaultNSC.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/PMA_DefaultNSC.m))
  - Added v2 subcatalog generation method which allows for linear penalty and linear satisfaction constraints (085aab7, 5091d6b)
  - Added custom subcatalog constraints for specific graph classes (6d57b60, 085aab7, 085aab7)
  - Subcatalogs are now sorted by the total number of ports to reduce average total computation time (6d57b60)
  - Both graph generation and isomorphism checking for each subcatalog is now done with the same job reducing computation time (6d57b60)
  - Bug fixes (5091d6b, b1bcedd)
- Updates to network structure constraints methods
  - Moved NSC checks to a separate function named [PMA_CheckNSCFeasibility.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/nsc/PMA_CheckNSCFeasibility.m) (a7ac593, 6d57b60)
  - Changed the names of many NSC fields so see [PMA_DefaultNSC.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/PMA_DefaultNSC.m) (6d57b60, b1bcedd)
  - Changed how ```NSC.loops``` works so that you can specify if loops are allowed or not without it being overwritten in 
[PMA_ExpandPossibleAdj.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/nsc/PMA_ExpandPossibleAdj.m) (6d57b60)
  - Added [PMA_Check4PathWithIntermediate.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/nsc/PMA_Check4PathWithIntermediate.m) which checks if there exists a path between a defined start and end node that contains a specified intermediate node (b1bcedd)
  - Bug fixes (0b2e600, b9517ad, b4a6f7e, d73be8a, 8326d71, e84b2e1)
- New plotting features, changes, and fixes
  - Added color library feature in [PMA_LabelColors.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/plot/PMA_LabelColors.m) (bea0de7) and custom coloring function (41f5429)
  - Added optional randomizer to the ordering of the graphs in the plot function (b1bcedd)
  - Added optional replicate numbers in plots (034b843)
  - Changed [PMA_PlotTreeEnumerate.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/plot/PMA_PlotTreeEnumerate.m) to show what edge was added, sort the tree graph, and other improvements (d0137f1)
  - Changed default plot function type to ```matlab``` (034b843)
  - Bug fixes (ca667b9, 74c8524) 
- New examples
  - Added many [OEIS](https://oeis.org/) examples with a standardized method for evaluating them (41f5429, 8d74a09, 085aab7, b1bcedd, 5091d6b, 58151e1, bea0de7, ca667b9)
  - Added [patterns](https://onlinelibrary.wiley.com/doi/abs/10.1002/sys.21370) examples (a9149cb)
- Dependency updates
  - Added [MFX 52301](https://www.mathworks.com/matlabcentral/fileexchange/52301) to replace existing perfect matching functions (f5ef2b1)
  - Added [MFX 68575](https://www.mathworks.com/matlabcentral/fileexchange/68575) which includes a faster implementation of base2dec (58151e1) 
  - Removed [MFX 44673](https://www.mathworks.com/matlabcentral/fileexchange/44673) (ca667b9)
  - Added [PMA_changem.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/utilities/PMA_changem.m) to remove a toolbox dependency (bea0de7)
- Mex files for the different graph enumeration algorithms are now generated during installation (ca667b9, 5620d6e, 58151e1, 13ed289)
- Changed [PMA_ParallelToggle.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/PMA_ParallelToggle.m) to allow more ways to control parallel pool creation (1c84354, 0b2e600, b9517ad, b1bcedd)
- Fixed bug in [PMA_SortAsPerfectMatching.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/pm/PMA_SortAsPerfectMatching.m) where the data type was too small (int8 -> int16) but some previous (old) examples now run out of memory on certain configurations (085aab7)
- Performance improvements to many subfunctions (41f5429, 58151e1, a9149cb, f5ef2b1, b9517ad, b1bcedd, 4dbc5b1, a7ac593)
- New helper functions for [connected components bins](https://github.com/danielrherber/pm-architectures-project/blob/master/src/utilities/PMA_ConnCompBins.m) (79a97bc), [cycle detection](https://github.com/danielrherber/pm-architectures-project/blob/master/src/utilities/PMA_DetectCycle.m) (4dbc5b1), [parent pointers](https://github.com/danielrherber/pm-architectures-project/blob/master/src/utilities/PMA_FixParentPointers.m) (74c8524), and [decimal labels](https://github.com/danielrherber/pm-architectures-project/blob/master/src/utilities/PMA_UpdateLn.m) (58151e1)
- Fixed issues some issues with generating structured graphs but not all methods are working at the time of release (b780435)