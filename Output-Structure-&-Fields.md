## Fields
When the code has completed for a particular architecture problem, the output is a structure with a length equal to the number of found graphs. Each graph will have the following fields:
* ```A``` : Adjacency matrix with binary-valued edges (double type with size n x n where n is the number of components)
* ```Am``` : Adjacency matrix with multiple edges possible between components (double type with size n x n where n is the number of components)
* ```L``` : String-based colored labels for each component replicate
* ```Ln``` : Number-based colored labels for each component replicate
* ```N``` : Perfect matching number between 1 and N!! where N is the maximum number of ports
* ```removephi``` : indices of the removed components from the initial components graph
* ```pylist``` : python-compatible adjacency matrix representation
* ```nnode``` : number of components
* ```colors``` : same as ```Ln``` 
* ```sumadj``` : number of connections in the connected components graph
* ```G``` : MATLAB graph object

## Example
Using ex_md161635_CaseStudy1.m, the first outputted graph has the following fields:
```
>> FinalGraphs{1}

ans = 

  struct with fields:

            A: [6×6 double]
           Am: [6×6 double]
            L: {'R'  'G'  'G'  'B'  'B'  'B'}
           Ln: [1 2 2 3 3 3]
            N: 945
    removephi: [0×1 double]
       pylist: [1×36 int8]
        nnode: 6
       colors: [1 2 2 3 3 3]
       sumadj: 8
            G: [1×1 graph]
````
There are a total of 16 entries in the structure ```FinalGraphs``` for this example.