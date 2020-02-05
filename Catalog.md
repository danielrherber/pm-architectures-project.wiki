The required input is a component catalog (or catalog). The catalog is represented by three elements denoted `{L,P,R}` and represents a graph structure space (an enumerable list of graphs with certain properties) consisting of [vertex-labeled graphs](http://mathworld.wolfram.com/LabeledGraph.html).

## Component Catalog Elements

#### `L` - Label Sequence
Label sequence (encoded as a cell array) representing `Nt` component types. Each label can be between 1-8 alphabetical characters and is case insensitive.
```matlab
L = {'A'}; % one component type (unlabeled graph)
L = cellstr(string(dec2base((1:Nt)+9,36)))'; % Nt distinct labels
L = {'R','G','B'}; % three component types
L = {'s','u','m','k','b','f','p','p'}; % eight component types (but two labeled the same)
```
_NOTE_: The cell array must not contain any numbers (internal issue that might be resolved in the future).

***
#### `P.min` & `P.max` - Port Sequence Bounds
Collection of two sequences (encoded as numeric vectors with `Nt` elements) that define lower and upper bounds on the number of ports for each component type with condition `all(P.min<=P.max) == true` and both vectors comprised of natural numbers including 0.
```matlab
P.min = 2; P.max = 2; % Nt = 1 and 2 ports for all L1
P.min = ones(Nt,1); P.max = P.min; % 1 port for all Nt component types
P.min = [1 2 3]; P.max = P.min; % 1 port for L1, 2 ports for L2, and 3 ports for L3
P.min = [1 3]; P.max = [1 6]; % 1 port for L1 and 3-6 ports for L2
```

***
#### `R.min` & `R.max` - Replicate Sequence Bounds
Collection of two sequences (encoded as numeric vectors with `Nt` elements) that define lower and upper bounds on the number of replicates for each component type with condition `all(R.min<=R.max) == true` and both vectors comprised of natural numbers including 0.
```matlab
R.min = 3; R.max = 3; % 3 replicates for L1
R.min = ones(Nt,1); R.max = R.min; % 1 replicate for all Nt component types
R.min = [3 2 1]; R.max = R.min; % 3 replicates for L1, 2 replicates for L1, 1 replicate for L3
R.min = [0 1]; R.max = [1 4]; % 0-1 replicates for L1 and 1-4 replicates for L2
```

## Examples

#### Example 1
```matlab
L = {'R','G','B'}; % labels
P.min = [1 2 3]; P.max = P.max; % ports
R.min = [3 2 1]; R.max = R.min; % replicates
```
Only 1 subcatalogs visualized below.

***
#### Example 2
```matlab
L = {'A'}; % labels
P.min = 2; P.max = 3; % ports
R.min = 2; R.max = 3; % replicates
```
7 subcatalogs all visualized below (note that only 4 have at least one feasible graph).

