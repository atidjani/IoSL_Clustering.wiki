In this chapter the performances of the different algorithms are analyzed. 

### Testing Environment ###
All the tests have been run on a DigitalOcean Machine  [Get the specifications of the machine is quite tricky, but I'll try to do my best]


### Experiments ###

#### STSC and Max number of Clusters ####
The first experiment regards the performances of Self-Tuning Spectral Clustering with different dataset sizes and different values for the max number of clusters

![STSC_MaxClusterPerformances](/uploads/3127b726d2e215690457ec34d6da79c6/STSC_MaxClusterPerformances.png)

(Max Number of clusters: GREEN: 10, BLUE: 15, RED: 30)
As expected, the computation time increases when the size of the dataset grows. The plot confirms the idea that increasing the Max number of clusters the computation time increases as well. 