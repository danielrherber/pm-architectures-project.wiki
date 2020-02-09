See commit message for fixes, changes, and new features. Thanks!

Fixes
- Fixed bug in INSTALL_PMA_project.m by readding contents after file deletion (assert.m)
- Fixed bug in PMA_GenerateWithSubcatalogs.m when a component type have replicates with different number of ports and the line-connectivity constraints where not update correctly (see PMA_ExtractLineConstraints.m for correct implementation)
- Fixed a bug in PMA_ParallelToggle.m where the pool was recreated when it should not have been

Changes
- Changed the names of some of the NSC fields
  - NSC.bounds.Nr -> NSC.Nr
  - NSC.bounds.Np -> NSC.Np
  - NSC.Bind -> NSC.lineTriple
  - NSC.A -> NSC.directA
  - opts.subcatalogfun -> NSC.userCatalogNSC
  - opts.customfun -> NSC.userGraphNSC
- Improved PMAex_md161635_suspensionConstraints.m

Features
- Added initial implementation of tree_v12DFS. Utilizes NSC.multiedgeA to limit the number of multiedges and loops during the graph generation process.
- Added optional randomizer to the ordering of the graphs in the plot function (use opts.plots.randomize = true)
- Added PMA_Check4PathWithIntermediate.m which checks if there exists a path between a defined start and end node that contains a specified intermediate node
- Added A108246, A134818, and A289158 to /examples/oeis/