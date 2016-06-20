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

##### Number of cluster expected #####
The runner requires in input as parameter the maximum number of expected cluster. In the original implementation of the runner this is not require and this parameter is set equal to the number of points. This however increases the computation time required to find the rotation matrix needed to find the optimal number of clusters and the assignment of each point to its cluster. The less the number of clusters expected, the smaller is the R matrix and so the faster is the execution of the algorithm.

##### Affinity Matrix computation #####

The computation matrix is done with the support of the functions:
```
double euclideanDistance(std::vector<double>&, std::vector<double>&)
``` 
This function is responsible of calculating the Euclidean Distance between the 2 points given as parameter as defined [here](https://en.wikipedia.org/wiki/Euclidean_distance#Definition)

```
double sigma(std::vector<std::vector<double>>, int);
```
This function is responsible of computing the tuning parameter. It does so by computing the distance (Euclidean) between the point (given in input as index in the dataset) and every other point in the dataset. It orders the distances in an ascending order and then select the Kth element. The element to select can be specified at the top of the source code of the runner with the constant K.


### Matlab ###


## Experiments##

**Dataset 0**

For the zero dataset the number of clusters that we can observe is:
3

Here the settings are:
Max amount of clusters:
10
K:
7
Similarity Cut:
1

The three clusters that are observed here are correct, when looking to the picture.

When the setting k is changed to 1 then one more cluster can be observed and this is four, so the K value is influencing the amount of clusters
![STSC-Dataset0](/uploads/b0a66794664a197680bdcf005b88f2c0/STSC-Dataset0.png)

At K is 17 the amount of clusters changes for the first time when k goes up.

At k is 100 and max amount of clusters is 14 the most clusters can be observed for dataset 0 these are 10 clusters.

At a K of 300 the server breaks down and there is no result anymore. Here the 1 CPU runs at 100%, but the result is not produced, optimizing the algorithm for using more CPUs might be a solution here. The k crashes when a number is chosen larger than the amount of vectors in the dataset. 

Concluding the observations on dataset 0 for the k value it has to be between 2 and 16 and the amount of clusters have to be 10. 


**Dataset 1**

![STSC-Dataset1](/uploads/77e3eb6ef308ac134aabd4e316d46dbb/STSC-Dataset1.png)

Here the settings are:
Max amount of clusters:
10
K:
7
Similarity Cut:
1

The amount of clusters that can be seen is three and this is optimal. We also see here that the minus points are on the other side of the y-axis.

When a K of 1 is chosen the amount of clusters goes to 8. 
Between 2 and 94 the amount of clusters stays three.
From  95 the value changes to 2 

**Dataset 2**

![STSC-Dataset2](/uploads/85c52404a3d62aa86dae77e271f43fb3/STSC-Dataset2.png)
Here the settings are:
Max amount of clusters:
10
K:
7
Similarity Cut:
1

The amount of clusters is here correctly three. 
When the k value of 1 is chosen there are 7 clusters
 Between 2 and 21 there is a good result with 3 clusters. 
From 22 on there are different clusters, 22 has four clusters

**Dataset 3**

![STSC-Dataset3](/uploads/476f32ed84dfab93ce298cae8b4d6972/STSC-Dataset3.png)
This dataset contains four big clusters and a lot of noise. 

Here the settings are:
Max amount of clusters:
10
K:
7
Similarity Cut:
1

The clusters detected by this algorithm is 6. This means as we can see that the noise is divided for some reason In two clusters and there are the four big clusters. 

With k is 1 there are four clusters detected. Here three big clusters are in one with noise, there are two clusters with some of points and one big cluster. 

With K is 2,3,5,6, 8-21  an optimal result is reached with five where there are four big clusters and the noise is in one cluster as well. 

With k is 4 there are 9 clusters detected.  From k is 22 on different clusters are detected extra. 

**Dataset 4**

![STSC-Dataset4](/uploads/b36e32a9f3f1950ac44e1e1d6e6959fb/STSC-Dataset4.png)
The  data sets contains 4 big strokes with points

The STSC algorithm finds them immediately with the standard settings: 
Here the settings are:
Max amount of clusters:
10
K:
7
Similarity Cut:
1

At k 1 also four clusters are found .
From k1 till k 51 the same amount of four clusters is found. At 52 there are two clusters found and at 70 10 clusters are even found. 

**Dataset 5**

![STSC-Dataset5](/uploads/f5bedd079c0741219982b925574fc47e/STSC-Dataset5.png)
Here the settings are:
Max amount of clusters:
10
K:
7
Similarity Cut:
1


The perfect three clusters are detected


**Flame dataset**

This is a dataset that was not proposed by the STSC algorithm here we can immediately see that the dataset isn't tested by STSC. STSC seems to be only working for the datasets proposed by the authors


## References ##
\[1\]: [Zelnik-Manor, Lihi, and Pietro Perona https://www.facebook.com/googlecz/videos/1170229826344915/?pnref=story. "Self-tuning spectral clustering." Advances in neural information processing systems. 2004.](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/blob/a3035d525fbfb3ceef56b1f372b20600d8ad5df1/Papers/SelfTuningClustering.pdf)