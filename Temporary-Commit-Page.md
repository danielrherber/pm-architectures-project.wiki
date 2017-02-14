See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed data type errors in RemovedColoredIsosPython.m
- Fixed MATLAB bug 1465853 related to isisomorphic function in RemovedColoredIsosMatlab.m 

Changes
- Changed ReorderCRP.m is now used by default to sort {C, R, P}
- Changed, in GenPortsGraph.m, the method for generating unique numbers given a string using a base 36 system
	- For example, base2dec('R1',36) = 973
	- Note that upper and lower case are the same
	- This approach is guaranteed to be unique for the strings '0' to '2GOSA7PA2GW' or 1-10 character uppercase strings
- Changed the examples by removing NSCs that were set to the default values
- Changed the names of the idetc2016_60212 examples to be more specific
- Changed ex_idetc201660212_CaseStudy1.m to include both tests in the paper
- Changed INSTALL_PM_Architectures_Project.m to better check for python and matlab isomorphism checking methods

Features
- Added NSC defaults to DefaultNSC.m (removed default assignments from GenPortsGraph.m)
- Added PythonIsoSetup.md to help with the installation of python
- Added examples for JMD journal paper MD-16-1635 (only changes are to the suspension case study). These examples are located at examples/md-16-1635