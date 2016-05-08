# Self-Tuning Spectral Clustering #

## Introduction ##

The algorithm is based on the paper [1]. The idea of this paper is to modify the standard algorithm for Spectral Clustering in a way that it doesn't require the number of clusters at the beginning of the execution. Two are the modifications proposed in the paper: a different way to build the affinity matrix and the idea of exploiting the eigenvectors structure to determine the optimal number of clusters.

### Creation of the Affinity Matrix ###

The affinity matrix is build with the formula A_ij = e^(-d^2(s_i, s_j) / sigma_i sigma_j) where sigma_i is the distance between the point s_i and its 7th nearest neighbour.

### Find the optimal number of clusters ###

To find the optimal number of clusters the algorithm exploits the structure of the eigenvectors of the Affinity Matrix. The algorithm requires the maximum number of clusters expected (C). From this it calculates the first C egivenvectors with the highest eigenvalues. Then it groups these eigenvectors in a matrix and tries to find a rotation matrix that minimize a cost function. By doing so it finds the best number of clusters and assign each point to its cluster. 

//Need improvements

## Implementations ##

### C++ ###

The C++ Code is available [here](STSC/cpp)

### Matlab ###


## References ##
\[1\]: [Zelnik-Manor, Lihi, and Pietro Perona https://www.facebook.com/googlecz/videos/1170229826344915/?pnref=story. "Self-tuning spectral clustering." Advances in neural information processing systems. 2004.](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/blob/a3035d525fbfb3ceef56b1f372b20600d8ad5df1/Papers/SelfTuningClustering.pdf)