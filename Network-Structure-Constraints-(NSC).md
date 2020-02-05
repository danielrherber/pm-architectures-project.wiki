A graph is said to be feasible if it satisfies all network structure constraints (NSCs). This page lists all available predefined NSCs and how to specify custom NSC checking functions. Many of the predefined NSCs are used during graph generation to improve the efficiency of the generation process (so should be used instead of a custom NSC checking function if applicable).

A specific problem's NSCs are parsed, data type and error checked, and assigned required default values in [PMA_DefaultNSC.m](https://github.com/danielrherber/pm-architectures-project/blob/master/src/PMA_DefaultNSC.m).

Below, the number of component types `Nt` is defined by `Nt = numel(L)`.

## Predefined NSCs

#### `NSC.connected` - Connected Graph
Boolean defining if the graphs must be a [connected graph](http://mathworld.wolfram.com/ConnectedGraph.html) (true) or 
require disconnected graphs allowed (false).
```matlab
NSC.connected = false; % [default] connected graph not required
NSC.connected = true; % connected graph required
```

***
#### `NSC.loops` - Loops
Scalar or appropriately-sized vector (`Nt x 1`) defining the maximum number of [loops](http://mathworld.wolfram.com/GraphLoop.html) for each component type
```matlab
NSC.loops = inf; % [default] no constraints on the number of loops
NSC.loops = 1; % allow a maximum of one loop per component
NSC.loops = 0; % no loops
NSC.loops = inf(Nt,1); % no constraints on the number of loops
NSC.loops = ones(Nt,1); % allow a maximum of one loop per component
NSC.loops = zeros(Nt,1); % no loops
NSC.loops = [0;1;2]; % no loops for L1, maximum 1 loop for L2, maximum 2 loops for L3
```

***
#### `NSC.simple` - Simple Components
Scalar or appropriately-sized vector (`Nt x 1`) defining if [multiedges](http://mathworld.wolfram.com/MultipleEdge.html) are allowed for each component type.
```matlab
NSC.simple = 0; % [default] multiedges allowed
NSC.simple = 1; % no multiedges
NSC.simple = zeros(Nt,1); % multiedges allowed
NSC.simple = ones(Nt,1); % no multiedges (but maybe loops)
NSC.simple = [1;0;1]; % multiedges allowed on L1 and L3 but not L2
```
_NOTE_: this will be changed to `NSC.multiedge` in the future.

***
#### `NSC.A` - Reduced Potential Adjacency Matrix
Appropriately-sized boolean matrix (`Nt x Nt`) where 1 indicates a connection is allowed between the component types indexed by the row and column index and 0 indicates this connection type is not allowed.
```matlab
NSC.A = ones(Nt); % [default] all connections are allowed
NSC.A = zero(Nt); % no connections are allowed
NSC.A = ~diag(ones(Nt,1)); % no similar components types connected (coloring-like problems)
NSC.A = [0,1;1,0]; % L1-L2 connections allowed but not L1-L1 or L2-L2
```
_NOTE_: this will be changed to `NSC.direct` in the future.

***
#### `NSC.Bind` - Line-Connectivity Constraints
Matrix of size `n x 3` where `n` is the number of line-connectivity constraints. Each row is a triple of integers [#1,#2,#3] corresponding to component types in `L` and is interpreted as: if L(1) and L(2) are connected, don't ever connect L(2) to L(3).
```matlab
NSC.Bind = []; % [default] no line-connectivity constraints
NSC.Bind = [1,2,3]; % if L1 and L2 are connected, don't ever connect L2 to L3.
NSC.Bind(2,:) = [3,2,3]; % 2nd constraint; if L3 and L2 are connected, don't ever connect L2 to another L3.
```
_NOTE_: this will be changed to `NSC.line` in the future.

***
#### `NSC.bounds.Nr` - Replicate Bounds
Two element vector defining upper and lower bounds on the total number of replicates (vertices) in each catalog.
```matlab
NSC.bounds.Nr = [0 inf]; % [default] no replicate bound constraints
NSC.bounds.Nr = [2 4]; % between 2 and 4 replicates (vertices)
```
_NOTE_: this might be changed to `NSC.Nr` in the future.

***
#### `NSC.bounds.Np` - Port Bounds
Two element vector defining upper and lower bounds on the total number of ports in each catalog. Similar to twice the number of edges were loops count twice. Each bound must be _even_, as is the case for all catalogs.
```matlab
NSC.bounds.Np = [0 inf]; % [default] no port bound constraints
NSC.bounds.Np = [6 14]; % between 6 and 14 ports
```
_NOTE_: this might be changed to `NSC.Np` in the future.

***
#### `NSC.S` - Structured Components
_NOTE: currently broken._
```matlab
NSC.S = []; % [default] currently broken
```

## Custom NSCs
Two different types of user-defined NSC checking functions can be specified. 

***
#### `opts.subcatalogfun` - User-Defined Catalog NSC Checker
A user-defined catalog-only NSC checking function can be specified. It will be applied after all subcatalogs are generated and predefined catalog-only NSCs checked. The inputs are:
- `L` is the original label sequence
- `Ls` is the list of all subcatalog indexed label sequences
- `Rs` is the list of all subcatalog replicate sequences
- `Ps` is the list of all subcatalog port sequences
- `NSC` is the NSC structure
- `opts` is the options structure

The outputs are the `[Ls,Rs,Ps]` representing all subcatalogs that satisfy the user-defined NSCs.
```matlab
% none by default
opts.subcatalogfun= @(L,Ls,Rs,Ps,NSC,opts) myCatalogNSCfunc(L,Ls,Rs,Ps,NSC,opts);
```
_NOTE_: this might be changed to `NSC.userCatalogNSC` in the future.

***
#### `opts.customfun` - User-Defined Graph NSC Checker
A user-defined NSC checking function can be specified. It will be applied after all graphs are generated and predefined NSCs checked. The inputs are:
- `pp` is the information structure for the current graph (such as labels)
- `A` is the adjacency matrix
- `feasibleFlag` denotes if the current graph is still feasible

The outputs are the same `[pp,A,feasibleFlag]` where all outputs may be modified as needed in the user function.
```matlab
% none by default
opts.customfun= @(pp,A,feasibleFlag) myGraphNSCfunc(pp,A,feasibleFlag);
```
_NOTE_: this might be changed to `NSC.userGraphNSC` in the future.



## List of Default Values
```matlab
NSC.connected = false; % [default] connected graph not required
NSC.loops = inf; % [default] no constraints on the number of loops
NSC.simple = 0; % [default] multiedges allowed
NSC.A = ones(Nt); % [default] all connections are allowed
NSC.Bind = []; % [default] no line-connectivity constraints
NSC.bounds.Nr = [0 inf]; % [default] no replicate bound constraints
NSC.bounds.Np = [0 inf]; % [default] no port bound constraints
NSC.S = []; % [default] currently broken
% opts.customfun = @(pp,A,feasibleFlag) myGraphNSCfunc(pp,A,feasibleFlag); % none by default
% opts.subcatalogfun = @(L,Ls,Rs,Ps,NSC,opts) myCatalogNSCfunc(L,Ls,Rs,Ps,NSC,opts); % none by default
```

