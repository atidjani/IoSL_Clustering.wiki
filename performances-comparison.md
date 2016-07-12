In this chapter the performances of the different algorithms are analyzed. 

### Testing Environment ###
All tests have been executed on an Amazon EC2 VM of type c4.large. 

### Experiments ###

#### STSC and Max number of Clusters ####
The first experiment regards the performances of Self-Tuning Spectral Clustering with different dataset sizes and different values for the max number of clusters

![STSC_MaxClusterPerformances](/uploads/3127b726d2e215690457ec34d6da79c6/STSC_MaxClusterPerformances.png)

(Max Number of clusters: GREEN: 10, BLUE: 15, RED: 30)
As expected, the computation time increases when the size of the dataset grows. The plot confirms the idea that increasing the Max number of clusters the computation time increases as well. 

### OPTICS ###

#### EPSILON ####

Epsilon effects the performances of the algorithms. As can be seen from both a performance analysis of R (first image) and Java (second image). The blu points represent epsilon 10, yellow 5, red 1.

![R_eps](/uploads/ebbdf35ca270dbdada709a9fecc86481/R_eps.png)

![J_eps](/uploads/ce2b8c81d0ddfa6328ffb316945dcb4e/J_eps.png)

#### MinPts ###

In order Java, R and Python

![J_minPts](/uploads/2916207c89427eee2706c7590f6f81b5/J_minPts.png)

![R_minPts](/uploads/cad6ac125dc492425e100cb473765f94/R_minPts.png)

![P_minPts](/uploads/c95b81de92a8ef4853c79d2196b95e89/P_minPts.png)