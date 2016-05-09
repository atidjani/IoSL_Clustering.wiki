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

The C++ is an adaptation of the code available here: https://github.com/pthimon/clustering

#### Compilation and Running ####

The C++ Code is available in the repository. The code is divided in two directories. In the /lib there is the library that performs the STSC. 
The library requires Eigen2 that is a C++ library for linear algebra. In the /runner there is the code to read the dataset, compute the affinity matrix, call the library and print the output. The compilation process requires CMake.

The steps to compile and run the projects are:
* Compile the library
```
$ cd /lib
$ mkdir build && cd build
$ cmake ../lib/
$ make
```
* Compile the runner
```
$ cd /runner
$ mkdir build && cd build
$ cmake ..
$ make
```
* Run the runner
```
$ cd /runner/build
$ ./runner [Path to the dataset] [Max Number of Cluster Expected]
```

If the execution completes the output with the clustering will be in the `output` file. The format of the output is `feature_1,...,feature_n,#Cluster`. Run the visualizer script to plot the output.

#### Implementation details ####

The runner requires in input as parameter the maximum number of expected cluster. In the original implementation of the runner this is not require and this parameter is set equal to the number of points. This however increases the computation time required to find the rotation matrix that minimize the 

### Matlab ###


## References ##
\[1\]: [Zelnik-Manor, Lihi, and Pietro Perona https://www.facebook.com/googlecz/videos/1170229826344915/?pnref=story. "Self-tuning spectral clustering." Advances in neural information processing systems. 2004.](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/blob/a3035d525fbfb3ceef56b1f372b20600d8ad5df1/Papers/SelfTuningClustering.pdf)