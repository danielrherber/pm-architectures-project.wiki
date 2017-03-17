See commit message for fixes, changes, and new features. Thanks!

Changes
- Changed RemovedColoredIsos to not output typearray
- Changed TreeSaveGraphs to handle the displevel
- Changed RemovedColoredIsosMatlab and RemovedColoredIsosPython
  - Now allows arbitrary Graphs structure as long as Graphs.A and Graphs.Ln are provided
  - Large amounts of code cleanup and comments 

Features
- Added NSC.flag field for Nflag, Cflag, and Bflag
- Added tree_v7 options (algorithm not publically available)
- Added some additional cases to mycolorstr
- Added ConvertGraphs2Cell (a future version will change the output structure from cell to struct)
- Added a new type of NSC (only available with tree_v7)
  - CreateBMatrix generates the nxnxn matrix
  - Updates to TreeEnumerateGather