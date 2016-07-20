In this chapter the performances of the different algorithms are analyzed. 

### Code##

The tool box for the performance analysis is composed by several Python Scripts and are contained in the `Scripts` directory. The scripts require the following libraries: Numpy, SciPy, Sklearn. The directory contains:
* `DatasetGenerator.py`: The Python script generate several synthetic normal datasets of the sizes specified in the `sizes` list. It possible to modify the number of "blobls" by changing the `centers` parameter in the `make_blobls` function
* `Executors`: The scripts contained in this directory are responsible of running the tests and print the different times in an output file. The structure of the scripts is similar for all the algorithms. The script, using the Python _subprocess_ library creates another process and runs the algorithm on that process. The datasets for the experiments have to be placed in the `/tmp` directory. A timer is started before that the script invokes the algorithm and stopped when the algorithm returns. The difference is saved in a list and printed out to a file. For every configuration of the parameters the script runs the algorithm three times. The scripts have to be invoked form the parent directory of the project otherwise there could be some path errors. The function to compute the time used by the script is `time.time()`. To measure the performances in Python it is suggested the using of the function `time.ctime()`, however, this functions measures only the time spent executing python instructions. The algorithms are executed by another process and in the meanwhile the Python script is idle. This means that `time.ctime()` returns a value that does not take into account the time that the algorithms took to elaborate the result, but only the time taken by the script to invoke the algorithm. `time.time()` is therefore an obligated choice to measure the performance of the different algorithms.
Particular focus has to be placed on the scripts that runs the R tests. Because the command line script that runs the Gradient Clustering compiles at every invocation the C++ source code, we modified the R script in a way that it starts a timer before the invocation of the OPTICS function, but after the compilation of the c++ code, and stops it after that the gradient clustering function has returned. The time is the returned to the Python scripts that collects all of them and print them on the output file. The R script modified can be found in `Script/Executors/R`.
* `Plotters`:  This directory contains four scripts. All the scripts use the Python library `Matplotlib`. They take in input a text file produced by the executor and plot the plot on a Pdf file.
* * `CppPlotPerformance.py`: The script is responsible for  the plotting of the results of performance test of the STSC code. STSC has a different set of datasets than OPTICS because it can't handle large datasets.
* * `Eps.py`: This script plots  the results for the epsilon/xi/angle/threshold tests
* * `MinPts.py`: This script plots the performance tests with the min points
* * `numClusters.py`. This script plots the performance test with the different number of clusters in the dataset.

### Testing Environment ###
All tests have been executed on an Amazon EC2 VM of type c4.large. 

### Experiments ###

#### STSC and Max number of Clusters ####
The first experiment regards the performances of Self-Tuning Spectral Clustering with different dataset sizes and different values for the max number of clusters

![C_maxClusters](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/3b961f651a5dc9b8b4a76413f9149798/C_maxClusters.png)

(Max Number of clusters: GREEN: 10, BLUE: 15, RED: 30)
As expected, the computation time increases when the size of the dataset grows. The plot confirms the idea that increasing the Max number of clusters the computation time increases as well. 

#### STSC and Similarity Cut ####

![C_similarity](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/dd50db4db68ecb2730f7405a653b1b45/C_similarity.png)

There is no difference between a similarity cut of 1, 2.5 and 5.  However, if the similarity cut is too low, the software doesn't give a result in a reasonable amount of time (example 1500 pts, similarity cut 0.8, more than 30 minutes of execution and still not result). Ana suggests that cutting the similarity for distance points and set it to zero can create a singular matrix and then it's impossible to rotate the matrix.  - Max number of clusters 10, K 7, stop 0.001 (default)

#### STSC and Stop Criteria ####

![C_stop](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/b2448995150fdd6e175c49da602f5af8/C_stop.png)

If the stop criteria is set to 0.0001 (RED) there is a slightly degradation of the performance, especially for large datasets. There is however no significant difference between 0.01 (Green) and 0.001 (Blue) - Max number of clusters 10, K 7, sim cut 5

#### STSC and number of clusters ####

![C_numClusters](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/45a03ae5add0840dc1a7e7c0f321d867/C_numClusters.png)

Max number of clusters 15, dataset size 1500, K 7, similarity cut 10, stop criteria 0.001.

As can be seen, there is no clear relation between the number of clusters in the dataset and the time that the algorithm takes to compute.

### OPTICS ###

Java Elki is clever and exploits multithreading

#### EPSILON ####

Epsilon effects the performances of the algorithms. As can be seen from both a performance analysis of Java (first image) and R (second image). The blu points represent epsilon 10, yellow 5, red 1.
min_pts = 10 
angle = -0.5  / xi = 0.10

![J_eps](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/e128f3f299f4efef99a706a108a861e0/J_eps.png)

![R_eps](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/0ce00e7124a1a94e771a81b19e02693f/R_eps.png)

#### MinPts ###

In order R, Java and Python
eps = 10
angle = -0.5/ xi = 0.10/ threshold = 0.75

![R_minPts](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/d54a613eee6bee063896db50740979c8/R_minPts.png)

![J_minPts](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/bbe60fa278e9f86043bd54e4dd15967b/J_minPts.png)

![P_minPts](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/e3f3e3b0ca2e71087e5e200668dc333b/P_minPts.png)

Green 5, Blue 10, Red 20, Yellow 30. 
For these plots we can see how there is a neat difference between 5 minPts and 30. However, there isn't a clear patter for what concerns 10 and 20

#### Number of clusters in the Dataset ####

We have generated some synthetical with a predefined number of clusters (X axis) to see if this influences the performances of the algorithms.
In order: Java, R, Python. Number of Points 5000, eps 10, minPts 10
 
![J_numClusters](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/0cdb9b2e6edeeac13ce4bfba24903627/J_numClusters.png)

![R_numClusters](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/26d0492260b6f000b80f1038cc1defea/R_numClusters.png)

![P_numClusters](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a5ff7fffe40788866a54e5e655931a40/P_numClusters.png)

#### R Angle ###

RED 120, YELLOW 140, BLUE 160
Eps 10, minpts 10

![R_angle](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/5118b9da9bdfb574c41e545fce160079/R_angle.png)

#### Java Xi ####

RED 0.05, YELLOW 0.075, BLUE 0.1
Eps 10, minpts 10 

![J_xi](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/503de5cf6222c97bb86a766ba21b4e2e/J_xi.png)

#### Python Threshold ####

RED 0.5, YELLOW 0.75, BLUE 0.9
minpts 10

![P_threshold](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/633d6df89cf214ffe421a85d390861d3/P_threshold.png)
