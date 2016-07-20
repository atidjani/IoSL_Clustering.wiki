# Self-Tuning Spectral Clustering #

## Introduction ##

The algorithm is based on the paper [1]. The idea of this paper is to modify the standard algorithm for Spectral Clustering in a way that it doesn't require the number of clusters at the beginning of the execution. Two are the modifications proposed in the paper: a different way to build the affinity matrix and the idea of exploiting the eigenvectors structure to determine the optimal number of clusters.

### Creation of the Affinity Matrix ###

The affinity matrix is build with the formula A_ij = e^(-d^2(s_i, s_j) / sigma_i sigma_j) where sigma_i is the distance between the point s_i and its 7th nearest neighbour.

### Find the optimal number of clusters ###

To find the optimal number of clusters the algorithm exploits the structure of the eigenvectors of the Affinity Matrix. The algorithm requires the maximum number of clusters expected (C). From this it calculates the first C egivenvectors with the highest eigenvalues. Then it groups these eigenvectors in a matrix and tries to find a rotation matrix that minimize a cost function. By doing so it finds the best number of clusters and assign each point to its cluster. 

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
$ ./runner [Dataset] [# Exp. Clusters] [K Value] [Similarity Cut] [Stop Criteria]
```

The parameters to give in input to the runner are:
* `Dataset`: A txt file containing all the points of the dataset. The dataset should respect the following format:`feature_1,feature_2`, one point for each line. Each point should be a bi-dimensional point. 
*  `# Exp. Clusters`: The maximum number of expected clusters. Please bare in mind that the higher is this value, the higher is the computational time. (For more info see the Performance Analysis in the Pdf documentation).
* `K Value`: The K value to use as scaling parameter during the building of the affinity matrix.
* `Similarity Cut`: If 2 points have a distance (Euclidean Distance) greater than the Similarity Cut then the similarity in the affinity matrix will be 0.
* `Stop Criteria`: To compute the cluster assignment, the matrix X (See original paper) is rotated several time. After each rotation a "cost function" is computed to evaluate the quality of the rotation. The algorithm terminates when the difference of the cost function between two iterations is lower than the Stop Criteria. 


The output will be in a file called  `output`. The format of the output is `feature_1,feature_2,#Cluster`. 

#### Implementation details ####

##### Number of cluster expected #####
The runner requires in input as parameter the maximum number of expected cluster. In the original implementation of the runner this is not require and the parameter is set equal to the number of points. This however increases the computation time required to find the rotation matrix needed to find the optimal number of clusters and the assignment of each point to its cluster. The lower the number of clusters expected, the smaller is the X matrix and so the faster is the execution of the algorithm.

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


### Tests ###

#### Influence of the maximum number of clusters ####

The maximum number of clusters is not a parameter included in the original paper, however it has been included in our implementation to speedup the execution. The parameter reduces the size of the matrix of eigenvectors that has to be rotate multiple times to find the optimal clusters. As long as the maximum number of cluster is greater that the real number of clusters, this parameter *has no* effect on the clustering of the points. Some experiments to support this thesis:

2 circle blobs, small gap (parameters: #MC 10, K 7)

![1](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/2cd96fe70f2aa3cf4b8061b66bbc85b6/1.png)

2 circle blobs, small gap (parameters: #MC 15, K 7)

![Screenshot_from_2016-06-22_18-16-10](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/62c42a6d176ca39680ef05df976cc3ab/Screenshot_from_2016-06-22_18-16-10.png)

2 circle blobs, small gap (parameters: #MC 30, K 7)

![3](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/2129e03b608b94787a5722142b68ccd6/3.png)

2 ellipse blobs with medium gap  - Max # Clusters 10 

![10](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/f5b19ba6fe81b33ff4c1ed8c2e21876f/10.png)

Max # Clusters: 15

![15](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/2d065e717f3be65359107d353cb93747/15.png)

Max # Clusters: 30

![30](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/68df60d584450ea40576be36ecdb0e7c/30.png)

Max # Clusters: 50

![50](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a268550851e76a104d486ba90cc0959a/50.png)

For the 2 ellipse blobs with small gap the algorithm doesn't work properly. For #MC equal to 10/15/30 the number of clusters returned is always 6:

![4](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/d6b4ca63a9e668c1750614fa58cbd143/4.png)

Even if we "cheat" and we ask the algorithm to cluster the dataset in only two clusters the result is not what expected:

![5](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/573f2c466e97edb40475c32c8525a1e8/5.png)

A guideline to choose this parameter: set it higher than the expected number of clusters. If you get a number of clusters equal to the value setted, you should consider to increase the number of clusters expected to verify if the first result was correct. However, if you get  a lower number of cluster and the clustering is wrong, lowering the maximum number of clusters might not fix the problem, as seen in the last example. You should consider working with the K parameter

#### Influence of K ####

K is a much more interesting parameter. In the original paper the authors suggested that the value 7 is a good value for this parameter. From our testing we observe that 7 is actually a good value and it works in most of the cases, even when the boundaries between the clusters are not really clear. Unfortunately there as some cases where the K value has to be adjusted.

Some cases when the value 7 works:

![6](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/b2f80c04c602635357545bb74ab8320c/6.png)

![7](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/3e6a6d58c4936a29fc194651708ad2f8/7.png)

![Screenshot_from_2016-06-22_18-16-10](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/d5a296b0536738ce9608215e76c6cf79/Screenshot_from_2016-06-22_18-16-10.png)

![oval_medium](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/0892c5ab33e0681d25cdbcf02503c929/oval_medium.png)

It's interesting to note as, if 7 works, also increasing the value of K works fine as well (Maybe with some changes in the boundaries).
![7](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a610b4de0342d00b673a1250f2eb988c/7.png)

8

![8](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/346e2987a38e829402f895141538ad7f/8.png)

9

![9](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/945fcc9e5ab0fc598c73898def81d90f/9.png)

10

![10](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/e3a74baeaeef873618fd6ed1291fcb56/10.png)

15

![15](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/ea7f6d300b03e8e37121b7f7019f1729/15.png)

20

![20](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/21975dd5c89e212d9dc845ea2d8df711/20.png)

50 

![50](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/0fa763698fb035a4f0663ebeafe747b4/50.png)

100

![100](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/8de61063287c2c4349919c621181c71a/100.png)

Increasing too much, however, can screw the clustering.

![7](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/cb959cf3f4b77605b717c14e18c98e5a/7.png)

8

![8](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a27d4ecc6fa47b025ecc1cba83ad7913/8.png)

9

![9](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/356c07ed8e477176c2f44b1b7089bfeb/9.png)

10

![10](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/f8aa90610406804e8ff08a1dc03c42cb/10.png)

15

![15](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/d4e9f19ed103607cd06b3d4b316b0602/15.png)

20

![20](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/fc88f72b3f6fba138bd7512dc705f7c9/20.png)

50

![50](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/d9f00d04386b72bcc115c8d3a7f24b24/50.png)

Some cases when the value 7 *doesn't* work.
Oval 3 with Small Gap. Haven't figured out a parameters setting to have this sample working

![7](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/d53db9de3e90c09231773201e609ae35/7.png)

For Oval 3 large. 7 doesn't work, however 8 does.

![7](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/f97951e7a14a6592a4e314ac1785e70f/7.png)
![8](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/e061fe2bca429935756399ce4d63f63b/8.png)

Sometimes, changing the K value doesn't help

![8](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/3b4b598a135efb99d0b17b155f32cc57/8.png)

8

![7](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/804176a73221a6ec212cb0e75cf7e409/7.png)

9

![9](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/f6b93742b2d4aba4cc1ebb84f41e9853/9.png)

10

![10](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/14eb77ec87d1c013a52465f09e7d273f/10.png)

15

![15](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/695c886e2457d9898c8d89801b3cc0a6/15.png)

20

![20](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/c1e004eca82b6bf4f70582b20a7b1cf6/20.png)

25

![25](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/dcc95080cb51edf8f47b9cbd45913962/25.png)

30

![30](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/3385964cfbb28440daf2a2d1ac80d1eb/30.png)

50

![50](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/598c0c9ae398de5f6e6ef3d8939403ad/50.png)

In general 7 works fine for several datasets. In case that 7 doesn't work a slightly increase of the value *should* fix the problem. If the clustering isn't fixed for a K value <= 10, it is highly likely that no K value is going to fix the problem. 
A standard approach to determine the right value of K is to execute the same algorithm with different values of K in the range 7<= K <= 15. If the algorithms returns the right clustering with K = 7 then increasing the value up to 15 doesn't produce bis shifts in the clustering (just the borders might change). On the contrary, if the algorithm doesn't give the right result for K = 7, running the algorithm with K in the range 7 <= K <= 15 will help to determine for which K the clustering doesn't have big shifts anymore. 

#### Influence of the similarity cut  ####

Setting the similarity between points to 0 if the distance is higher than a given threshold doesn't solve the problems of the algorithm if it fails to return the correct clustering. In addition, setting the threshold too low (0.1 for instance) increase dramatically the computation time. 

#### Influence of the stop criteria ####

As can be seen in the following examples sometimes, changing the Stop criteria doesn't change or improve the quality of the clustering. 

0.01
![circle0.01](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/d23fe2fe9acbf99cdd0a6c922c8699bd/circle0.01.png)

0.001

![circle0.001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/89b4bba99e555064d40a4aaeddcd8a19/circle0.001.png)

0.0001

![circle0.0001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/b19bd1239847354e9b3a68ac286197c5/circle0.0001.png)

0.00001

![circle0.00001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/75c4f45526699e1650abf0d9e84ca247/circle0.00001.png)

0.01

![large_0.01](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/913793a2546368e07ae90e0f347faeb1/large_0.01.png)

0.001

![large_0.001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/356abc67abcf1bd51ec50d123c5b59e9/large_0.001.png)

0.0001

![large_0.0001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/9429a02a1416bf53680f746c1850fb41/large_0.0001.png)

0.00001

![large_0.00001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/535d5f3b32d3a63742f28e797d9986cb/large_0.00001.png) 

Sometimes, it can increase the quality of the clustering

0.01

![0.01](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/db4dcdc639a07299b99b84c6afef075c/0.01.png)

0.001

![0.001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/4cc16ccbe3953992bf4466df4a002611/0.001.png)

0.0001

![0.0001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/f8df633655e214a44047d3a0e22a2afc/0.0001.png)

0.00001

![0.00001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/2589e29298f1b03c638d7a551f698ed6/0.00001.png)

However in some cases, decreasing the stopping criteria can lead to a complete wrong clustering.

0.01

![0.01](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/71841d14f7ff73ddc94b8b198c766829/0.01.png)

0.001

![0.001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/168fabdc768577d9d362b652423fee8b/0.001.png)

0.0001 - This generates 17 different clusters

![0.0001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/690d6379116547226980e4a023d7dd4c/0.0001.png)

0.00001 - This generates >= 30 different clusters

![0.00001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/9252d56a1d6c8bc3b5698a37566f144c/0.00001.png)

### Complex Datasets ###

`0.txt` -> Works fine with K = 7, Stop 0.001
`1.txt` -> Works fine with K = 7, Stop 0.001
`2.txt` -> Works fine with K = 7, Stop 0.001
`3.txt` -> Doesn't work fine with K = 7, Stop 0.001 (Can be fixed by setting the K to 8 or Stopping to 0.0001)
`4.txt` ->  Works fine with K = 7, Stop 0.001
`5.txt` -> Works fine with K = 7, Stop 0.001

## References ##
\[1\]: [Zelnik-Manor, Lihi, and Pietro Perona https://www.facebook.com/googlecz/videos/1170229826344915/?pnref=story. "Self-tuning spectral clustering." Advances in neural information processing systems. 2004.](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/blob/a3035d525fbfb3ceef56b1f372b20600d8ad5df1/Papers/SelfTuningClustering.pdf)
