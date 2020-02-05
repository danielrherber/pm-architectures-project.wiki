Add NSC description.

#### `NSC.connected` - Connected Graph
Boolean defining if the graphs must be a [connected graph](http://mathworld.wolfram.com/ConnectedGraph.html) (true) or 
require disconnected graphs allowed (false).
<details><summary>Examples and Default Value</summary>
<p>

```matlab
NSC.connected = false; % [default] connected graph not required
NSC.connected = true; % connected graph required
```

</p>
</details>

#### `NSC.loops` - Loops
Scalar or appropriately-sized vector (`Nt x 1`) defining the maximum number of [loops](http://mathworld.wolfram.com/GraphLoop.html) for each component type
<details><summary>Examples and Default Value</summary>
<p>

```matlab
NSC.loops = inf; % [default] no constraints on the number of loops
NSC.loops = 1; % allow a maximum of one loop per component
NSC.loops = 0; % no loops
NSC.loops = inf(Nt,1); % no constraints on the number of loops
NSC.loops = ones(Nt,1); % allow a maximum of one loop per component
NSC.loops = zeros(Nt,1); % no loops
NSC.loops = [0;1;2]; % no loops for L1, maximum 1 loop for L2, maximum 2 loops for L3
```
</p>
</details>

#### `NSC.simple` - Simple Components
Scalar or appropriately-sized vector (`Nt x 1`) defining if [multiedges](http://mathworld.wolfram.com/MultipleEdge.html) are allowed for each component type.
<details><summary>Examples and Default Value</summary>
<p>

```matlab
NSC.simple = 0; % [default] multiedges allowed
NSC.simple = 1; % no multiedges
NSC.simple = zeros(Nt,1); % multiedges allowed
NSC.simple = ones(Nt,1); % no multiedges (but maybe loops)
NSC.simple = [1;0;1]; % multiedges allowed on L1 and L3 but not L2
```

</p>
</details>


### Reduced potential adjacency matrix
NSC.A

<details><summary>Examples and Default Value</summary>
<p>

```matlab

```

</p>
</details>

#### `NSC.bounds.Nr` - Replicate Bounds
Two element vector defining upper and lower bounds on the total number of replicates (vertices) in each catalog.
<details><summary>Examples and Default Value</summary>
<p>

```matlab
NSC.bounds.Nr = [0 inf]; % [default] no replicate bound constraints
NSC.bounds.Nr = [2 4]; % between 2 and 4 replicates (vertices)
```

</p>
</details>

#### `NSC.bounds.Np` - Port Bounds
Two element vector defining upper and lower bounds on the total number of ports in each catalog. Similar to twice the number of edges were loops count twice. Each bound must be _even_, as is the case for all catalogs.
<details><summary>Examples and Default Value</summary>
<p>

```matlab
NSC.bounds.Np = [0 inf]; % [default] no port bound constraints
NSC.bounds.Np = [6 14]; % between 6 and 14 ports
```

</p>
</details>

#### `NSC.S` - structured components boolean vector
