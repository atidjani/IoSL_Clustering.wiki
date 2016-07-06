In this chapter the performances of the different algorithms are analyzed. 

### Testing Environment ###
All the tests have been run on a DigitalOcean Machine  Intel(R) Xeon(R) CPU E5-2630L 0 @ 2.00GHz  -> 2 cores, 2Gb memory, SSD disks.
In the following tests, only the time was considered and not the quality of the clustering.

### Experiments ###

#### STSC and Max number of Clusters ####
The first experiment regards the performances of Self-Tuning Spectral Clustering with different dataset sizes and different values for the max number of clusters

![STSC_MaxClusterPerformances](/uploads/3127b726d2e215690457ec34d6da79c6/STSC_MaxClusterPerformances.png)

(Max Number of clusters: GREEN: 10, BLUE: 15, RED: 30)
As expected, the computation time increases when the size of the dataset grows. The plot confirms the idea that increasing the Max number of clusters the computation time increases as well. 

### OPTICS ###

#### R ####

In the first test we can see the performances of the algorithm on  datasets of different sizes with different values of minPts.  For this execution eps was fixed to 10.

![RPerformances_minPts](/uploads/4270590cfb713163e2c052841aa9c23e/RPerformances_minPts.png)

(minPts: GREEN: 5, BLUE: 10, RED: 20, YELLOW: 30)

As can be seen from the plot, the number of minPts has no significant influence on the computation time. 

The second test analyzes the performances with different values of eps. If fails to give a result in a reasonable amount of time for 1750 dataset.

![RPerfomances_eps](/uploads/83a788b32b4126fbde178d222f8cb9d5/RPerfomances_eps.png)

(eps: GREEN: 0.1, BLUE: 0.5, RED: 1, YELLOW: 5)

#### Python ####

Min Points

![Python_eps](/uploads/5b31787f7d59284b7ed401bc43bb69f2/Python_eps.png)

(minPts: GREEN: 5, BLUE: 10, RED: 20, YELLOW: 30)
### Notes ###
* If compared with STSC, OPTICS has lower computational time. However, it takes a lot of time (don't how much) to compute with datasets bigger or equals to 2000 points.
