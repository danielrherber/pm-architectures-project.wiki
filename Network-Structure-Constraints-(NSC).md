Add NSC description.

#### `NSC.connected` - Connected Graph
Boolean defining if the graphs must be a connected graph (true) or 
require disconnected graphs allowed (false)
```
NSC.connected = false; % [default] connected graph not required
NSC.connected = true; % connected graph required
```

### Self Loops
allow self loops (replicate-wise vector)

### Simple Components
require simple components but maybe loops (replicate-wise vector)
NSC.simple

### Reduced potential adjacency matrix
NSC.A

### Replicate Bounds
NSC.bounds.Nr

### Port Bounds
NSC.bounds.Np

### structured components boolean vector
NSC.S = [];