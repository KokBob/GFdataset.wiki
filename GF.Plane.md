## Motivation
Mainly to create graphs from the tetrahedral structures.
Familiarizing with how to work with a more real application.
![Full plane model ](https://static.wixstatic.com/media/7ae5b2_ce50e7b0d5214701aa37eb55724f4092~mv2.png/v1/fill/w_600,h_327,al_c,q_85,usm_0.66_1.00_0.01/7ae5b2_ce50e7b0d5214701aa37eb55724f4092~mv2.webp)

## Description
The plane model is one half 
![Half plane model](https://static.wixstatic.com/media/7ae5b2_b98523c94a2644abadcea0392f29930b~mv2.png/v1/fill/w_600,h_327,al_c,q_85,usm_0.66_1.00_0.01/7ae5b2_b98523c94a2644abadcea0392f29930b~mv2.webp)

### Material
Steel E=210E6 MPa, mu=0.3

### Mesh 

![Mesh of Plane for GNN](https://static.wixstatic.com/media/7ae5b2_3b1b59d011b24b78b9d643e9e4276c2a~mv2.png/v1/fill/w_600,h_327,al_c,q_85,usm_0.66_1.00_0.01/7ae5b2_3b1b59d011b24b78b9d643e9e4276c2a~mv2.webp)

Total number of nodes: 4758
Total number of elements: 15266
      15266 linear tetrahedral elements of type C3D4

### Loads and BCS
* Gravity 9780 mm.s-2
* Pressure uniform .5 MPa
* The symmetry of the plane in the characteristic middle 
* Fixed position at space 

![Boundary conditions and loads](https://static.wixstatic.com/media/7ae5b2_7d3d9eb55ac44bf08a545bda629d3922~mv2.png/v1/fill/w_600,h_255,al_c,q_85,usm_0.66_1.00_0.01/7ae5b2_7d3d9eb55ac44bf08a545bda629d3922~mv2.webp)

![Equivalent stress at model overview](https://static.wixstatic.com/media/7ae5b2_7a874a2055b340e9a44c12a6bcc46735~mv2.png/v1/fill/w_600,h_255,al_c,q_85,usm_0.66_1.00_0.01/7ae5b2_7a874a2055b340e9a44c12a6bcc46735~mv2.webp)


## Graph characteristics
