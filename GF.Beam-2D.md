## Motivation
To have the "Hello world of GNNFEM" dataset simplest model as possible which can be easily supported by standard mechanic equation(s)

## Description
Model of Beam 2D defined as shell structured geometrical model with aim to fast solution/trained graph.

### Material
Steel E=210E6 MPa, mu=0.3
### Mesh 
S4
![Beam 2D Mesh](https://static.wixstatic.com/media/7ae5b2_035cac204d014668b2fbad7ca4952a04~mv2.png/v1/fill/w_600,h_259,al_c,q_85,usm_0.66_1.00_0.01/7ae5b2_035cac204d014668b2fbad7ca4952a04~mv2.webp)

### Loads and Boundary conditions
See the figure
![Beam 2D smis](https://static.wixstatic.com/media/7ae5b2_4732f955316b43508cb33bfeb9973d6c~mv2.png/v1/fill/w_600,h_259,al_c,q_85,usm_0.66_1.00_0.01/7ae5b2_4732f955316b43508cb33bfeb9973d6c~mv2.webp)

## Graph characteristics
Graph consists out of:
* len_U = 33 ... Number of nodes
* len_V = ... Number of edges defined by connections between elements of beam

### Graph input and output data
   * len_X = 6  ... number of input nodes
   * len_y = 33 - 6 = 27  ... number of input nodes

for each frame from analysis is exported for each u_i of the  ****U 

![Beam 2D : inputs for graph](https://static.wixstatic.com/media/7ae5b2_4bef0647ba19420483ac2b45e8532dab~mv2.png/v1/fill/w_600,h_259,al_c,q_85,usm_0.66_1.00_0.01/7ae5b2_4bef0647ba19420483ac2b45e8532dab~mv2.webp)



