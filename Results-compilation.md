Input file (INP) is mainly consisting from information regarding vertices position and its labels. Furher information is for GNN insignificant. 

```mermaid
graph TD;
  INP-->Nodes&Edges-->Adjacency Matrix;
  RES-->y;
```


Here is a simple flow chart:

```mermaid
graph TD;
    Geometry --> Mesher/preprocessor--> Processor;
    A-->C;
    B-->D;
    C-->D;
```