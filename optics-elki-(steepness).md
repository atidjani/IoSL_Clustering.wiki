# Optics Elki (steepness)#

Here analysis is done on the Elki implementation of optics with the steepness.


## Analysis step 1 (blob 2 circles)##


### Circle Large ###

In the beginning we can see everything in one cluster and by the reachability plot we can determine better parameters
![Optics-circle-large-reachability](/uploads/5ead73e36bf4ffab5e7ed01deeb69678/Optics-circle-large-reachability.png)

The first observation we can do is that the epsilon is around 0,35. The Minpoints are put around 15. The steepness we first still have to guess and we choose 0.33 for steepnessxi.








## Analysis Java Elki txt 5 ##




After testing the optimal settings for Elki to get the best two clusters is:

Settings

Optics steepness: 0.33

Epsilon: 0.09

MinPts: 10

These settings are done by visualized testing. 

 ![Elki Cluster look](Images/elkiClusterLook.png)

 ![Elki result](IoSL_Clustering/Images/elkiResult.png)

In the result we can see two clusters a surrounding ring of noise. Close to the cluster we can see dot's that are still close to the cluster and therefore included. This means the algorithm does not show a optimal result. The ring is not seen as a cluster, since the points are not dense enough to each other. 
According to the authors of [3] the result schould like like this:

 ![Author result](IoSL_Clustering/Images/ResultSelftuningclusteringtxt5.png)

For the performance we had a quick result that it takes 19 ms to make the database connection. Then 63 ms for the runtime 

