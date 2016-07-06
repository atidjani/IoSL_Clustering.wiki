In this chapter the performances of the different algorithms are analyzed. 

### Testing Environment ###
All the tests have been run on a DigitalOcean Machine  [Get the specifications of the machine is quite tricky, but I'll try to do my best]
Intel(R) Xeon(R) CPU E5-2630L 0 @ 2.00GHz  -> 2 cores 2Gb memory

### Experiments ###

#### STSC and Max number of Clusters ####
The first experiment regards the performances of Self-Tuning Spectral Clustering with different dataset sizes and different values for the max number of clusters

![STSC_MaxClusterPerformances](/uploads/3127b726d2e215690457ec34d6da79c6/STSC_MaxClusterPerformances.png)

(Max Number of clusters: GREEN: 10, BLUE: 15, RED: 30)
As expected, the computation time increases when the size of the dataset grows. The plot confirms the idea that increasing the Max number of clusters the computation time increases as well. 

### OPTICS ###

#### R ####

In the first test we can see the performances of the algorithm on  datasets of different sizes with different values of minPts. 

![RPerformances_minPts](/uploads/4270590cfb713163e2c052841aa9c23e/RPerformances_minPts.png)

(minPts: GREEN: 5, BLUE: 10, RED: 20, YELLOW: 30)

As can be seen from the plot, the number of minPts has no significant influence on the computation time. 


### Notes ###
* If compared with STSC, OPTICS has lower computational time. However, it takes a lot of time (don't how much) to compute with datasets bigger or equals to 2000 points.
