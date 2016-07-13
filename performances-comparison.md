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

Java Elki is clever and exploits multithreading

#### EPSILON ####

Epsilon effects the performances of the algorithms. As can be seen from both a performance analysis of Java (first image) and R (second image). The blu points represent epsilon 10, yellow 5, red 1.
min_pts = 10 
angle = -0.5  / xi = 0.10

![J_eps](/uploads/e128f3f299f4efef99a706a108a861e0/J_eps.png)

![R_eps](/uploads/0ce00e7124a1a94e771a81b19e02693f/R_eps.png)

#### MinPts ###

In order R, Java and Python
eps = 10
angle = -0.5/ xi = 0.10/ threshold = 0.75

![R_minPts](/uploads/d54a613eee6bee063896db50740979c8/R_minPts.png)

![J_minPts](/uploads/bbe60fa278e9f86043bd54e4dd15967b/J_minPts.png)

![P_minPts](/uploads/e3f3e3b0ca2e71087e5e200668dc333b/P_minPts.png)

Green 5, Blue 10, Red 20, Yellow 30. 
For these plots we can see how there is a neat difference between 5 minPts and 30. However, there isn't a clear patter for what concerns 10 and 20

#### Number of clusters in the Dataset ####

We have generated some synthetical with a predefined number of clusters (X axis) to see if this influences the performances of the algorithms.
In order: Java, R, Python. Number of Points 5000, eps 10, minPts 10
 
![J_numClusters](/uploads/0cdb9b2e6edeeac13ce4bfba24903627/J_numClusters.png)

![R_numClusters](/uploads/26d0492260b6f000b80f1038cc1defea/R_numClusters.png)

![P_numClusters](/uploads/a5ff7fffe40788866a54e5e655931a40/P_numClusters.png)

#### R Angle ###

RED 120, YELLOW 140, BLUE 160
Eps 10, minpts 10

![R_angle](/uploads/5118b9da9bdfb574c41e545fce160079/R_angle.png)

#### Java Xi ####

RED 0.05, YELLOW 0.075, BLUE 0.1
Eps 10, minpts 10 

![J_xi](/uploads/503de5cf6222c97bb86a766ba21b4e2e/J_xi.png)

#### Python Threshold ####

RED 0.5, YELLOW 0.75, BLUE 0.9
minpts 10

![P_threshold](/uploads/633d6df89cf214ffe421a85d390861d3/P_threshold.png)