See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed how opts.parallel was presented in DefaultOpts
- Fixed a bug with iso functions with multiple bins

Changes
- Changed how the timers worked. More information is now displayed including total time (generate + iso check).
- Changed the names of some opts.
 - opts.portisofilter -> opts.fitlerflag
 - opts.save -> opts.saveflag
 - opts.dispflag -> opts.displevel
- Changed when messages are displayed to the command window. Now 3 levels (0:none, 1:minimal, 2:verbose).
- Changed behavior of INSTALL_PM_Architectures_Project (now automatically closes)


Features
- Added case 'tree_v6' option to TreeEnumerateGather (but not publicly available yet)
