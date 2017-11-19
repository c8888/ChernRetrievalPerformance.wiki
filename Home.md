Welcome to the ChernRetrievalPerformance wiki!

This is meant to be a high-performance oriented implementation of Phase Retrieval Algorithm (PRA) in Ultracold Atoms optical lattice with topological phases. PRA is used to determine the topological Chern number which is an invariant for each energy band of the system. 
Although Wolfram Mathematica is not the best software for high performance calculations on clusters, besides possibility of symbolical manipulation it utilizes parallel computation without much effort. Matlab would probably be better choice for this purpose but it's fairly expensive.

Things that speed up the program (=program limitations):
* For fast FFT execution in PRA we use space grid of 2^(N1) times 2^(N2) points
* Boundary conditions of all implemented functions are expected to be periodic, especially for small lattice node numbers. In particular all elementary cells in optical lattice should not be "cut" by the border!
* There are two versions of PRA: with known absolute value of wave function in real space and with only known "support" in real space. The first one converges much faster.
* Wave functions are calculated explicitly in real space for one elementary cell. Then all space is filled with these elementary cells. Then, the margin is added to the table for finite support.
 