# Optics Elki (steepness)#

Here analysis is done on the Elki implementation of optics with the steepness.


## Analysis step 1 (blob 2 circles)##


### Circle Large ###

In the beginning we can see everything in one cluster and by the reachability plot we can determine better parameter
![Optics-circle-large-reachability](/uploads/5ead73e36bf4ffab5e7ed01deeb69678/Optics-circle-large-reachability.png)

The first observation we can do is that the epsilon is around 0,35. The Minpoints are put around 15. The steepness we first still have to guess and we choose 0.33 for steepnessxi. This turned out to be everything included in one cluster. 

The second attempt is 0,11. Here we can clearly see the two rightly defined clusters. 

Then we try to find for which steepness area the right clusters are found.
For 0,01 - 0,06 there are a lot of small clusters found. After this the clusters are found. 
Since we know 0.33 is wrong we try lower and go for 0,2 this gives one cluster. 
Then we go lower and we find at steepness 0,17 two clusters. 
At the higher steepness (0.99) still one cluster is found)

So for an optimal result the steepness lies between 0,07 and 0,17

###  Circle Medium ###

for the circle medium we will first choose the same settings to find the cluster, but a different steepness of 0,11. Here we can see from the reachability plot that epsilon can be a little smaller to 0,31.

![Optics-circle-medium](/uploads/1616b91ec90e4cb0bca70448e21bce37/Optics-circle-medium.png)

We know try to find the steepness area for which the right clusters are found.
Since last time it was 0,07 we now try for 0,05, here  we find multiple clusters, so this is not optimal. 
For 0,06 we find the two clusters. Now the assumption is that we will find for 0,16 also two clusters and this is correct. 
For 0,17 we find again 1 cluster. So we can here see that we can find the range after about five tries.

### Circle small ###

Here we try first the same settings as in the medium circle. The observation here is that the clusters aren't recognized and there is one big cluster. When we try to put the steepness lower to 0,09 we still find no cluster. At 0,05 two clusters are found, but not the two big noise clusters. 0,02 until 0,04 give a lot of small clusters. So we are now assuming that playing with steepness 0,05 will make a better result. Our first assumption would be to increase the amount of minpoints. So we increased it to 50 and the result is only one cluster. Just as with 20 minpoints. Now with 10 min points we find a lot of clusters.
Second assumption is changing the epsilon. 
![Optics-circle-small-reachability](/uploads/edd74c8473e22f7d5dd7ce068ce218c6/Optics-circle-small-reachability.png)

By experimenting we found that it is not possible to make the clusters bigger, but with changing the epsilon it is possible to highlight the cluster centers. By doing this the core of the two different circles can be found. We see in the reachability plot above that the cut of the two circles happens around 0,11 so that is the epsilon we tried. 
![Optics-circle-small-cluster](/uploads/181e84b5a835c124ec45de4ae6ba1b6f/Optics-circle-small-cluster.png)

##  Takeaways circle  ##

* **An optimal steepness seems to lie between 0,07 and 0,17**
* **The epsilon can be found quick with one look to the reachability points**
* **When a cluster looks similar to a cluster seen before it is easier to find the other clusters**
* **When circles overlap it is not possible to find the clusters again, but by optimizing the epsilon and steepness the core of the cluster can be found**



## Ovals ##

### Oval small###



In oval small the optimal reachability plot and cluster seems to be gained for a steepness of 0,02.
![Optics-oval-small](/uploads/ecb721bf9c05a4560b73680990730579/Optics-oval-small.png)
 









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

