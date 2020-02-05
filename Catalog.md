Add content


#### `L` - Label Sequence
Label sequence (encoded as a cell array) representing `Nt` component types. Each label can be between 1-8 alphabetical characters and is case insensitive.
```matlab
L = {'A'}; % one component type (unlabeled graph)
L = cellstr(string(dec2base((1:Nt)+9,36)))'; % Nt distinct labels
L = {'R','G','B'}; % three component types
L = {'s','u','m','k','b','f','p','p'}; % eight component types (but two labeled the same)
```
_NOTE_: The cell array must not contain any numbers.

***
#### `P.min` & `P.max` - Port Sequence Bounds
Collection of two sequences (encoded as numeric vectors with `Nt` elements) that define lower and upper bounds on the number of ports for each component type with condition `all(P.min<=P.max) == true` and both vectors comprised of natural numbers including 0.
```matlab
P.min = 2; P.max = 2; % Nt = 1 and 2 ports for all replicates
P.min = ones(Nt,1); P.max = P.min; % 1 port for all Nt replicates
P.min = [1 2 3]; P.min = P.min; % 1 port for L1, 2 ports for L2, and 3 ports for L3
P.min = [1 3]; P.max = [1 6]; % 1 port for L1 and 3-6 ports for L2
```

***
#### `R.min` & `R.max` - Replicate Sequence Bounds
Collection of two sequences (encoded as numeric vectors with `Nt` elements) that define lower and upper bounds on the number of replicates for each component type with condition `all(R.min<=R.max) == true` and both vectors comprised of natural numbers including 0.
```matlab
R.min = 
R.min = 
```

### Example