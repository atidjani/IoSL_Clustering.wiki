# Optics Elki (steepness)#

Here analysis is done on the Elki implementation of optics with the steepness.




## General conclusion parameters##

### Epsilon ###

The epsilon value can be quickly found with Elki by looking at the reachability plot. 

![Optics-circle-large-reachability](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/5ead73e36bf4ffab5e7ed01deeb69678/Optics-circle-large-reachability.png)

We here for example see immediately that the epsilon is around 0,35. If you put it lower then the lines that go over the cutting point of epsilon will become noise. This can be useful when you want to find the core of the cluster.

![Optics-circle-small-reachability](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/edd74c8473e22f7d5dd7ce068ce218c6/Optics-circle-small-reachability.png)

By experimenting we found that it is not possible to make the clusters bigger, but with changing the epsilon it is possible to highlight the cluster centers. By doing this the core of the two different circles can be found. We see in the reachability plot above that the cut of the two circles happens around 0.11 so that is the epsilon we tried. 

![Optics-circle-small-cluster](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/181e84b5a835c124ec45de4ae6ba1b6f/Optics-circle-small-cluster.png)

### SteepnessXi 

A steepness approach
The steepness we first still have to guess and we choose 0.33 for steepnessxi. This turned out to be everything included in one cluster. 

The second attempt is 0.11. Here the two rightly defined clusters. 

Then we try to find for which steepness area the right clusters are found.
For 0.01 - 0.06 there are a lot of small clusters found. After this the clusters are found. 
Since we know 0.33 is wrong we try lower and go for 0.20 this gives one cluster. 

Then we go lower and we find at steepness 0.17 two clusters. 

At the higher steepness (0.99) still one cluster is found)

So for an optimal result the steepness lies between 0.07 and 0.17

For finding an optimal for a then smaller circle or larger we can now make a better assumption. 
The reasoning here is to choose a steepness value between 0.07 and 0.17  for a little smaller or larger circles.  
Then a good result will be found again. 

When the shapes are overlapping no perfect result can be found. With the epsilon then the core of the cluster can be found. 

#### Three circles steepness####
For a steepness of 0.11 there are three clusters are identified.

![Optics-circle-large-cluster-blob3](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a43b9c9811309fd9959e0bed8b72c7fa/Optics-circle-large-cluster-blob3.png)

 At 0,04 we see that one cluster identifies its outer points and one identifies its inner clusters. Here we see that the steepness influences both the core as the outer points. 

![Optics-circle-large-circles-cluster-blob3-outer_and_inner_points](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/db5444f46b39456064ae12210c08ccdf/Optics-circle-large-circles-cluster-blob3-outer_and_inner_points.png)

### Min Points ###

The minpoints can reduce the amount of clusters. At the ovals this seemed to be extremely beneficial 
Large oval steepness 0.04

![Optics-oval-large-cluster](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/656e80e5e02709b6346224f3effd3bce/Optics-oval-large-cluster.png)

When we increased the minpoints to 40. Three perfect clusters where found. The strange thing here is that in the red cluster there is at the corner a blue point. If we look to the yellow cluster we also see two orange points. For us it is unclear how this is possible. 

![Optics-oval-large-perfect](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/326d9b700f4c524f8c3ef7f9fed150c4/Optics-oval-large-perfect.png)

For the optics oval medium we know as well take a higher Minpoint number. The first try will be Minpoints 40. Here we can see less smaller clusters and the first valley is completely one cluster, which is good.  Increasing the number of minpoints to 60 makes the cluster the bottom left and right merge, so we choose minpoints 50. Here there are however still some improvements. There are some outer points clustered wrong in between the last two valleys (the points with highest epsilon) and the blue and orange cluster try to merge together. 

![Optics-oval-medium-reachability2](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/81a52a74f69a34fc832301f840af18dc/Optics-oval-medium-reachability2.png)

![Optics-oval-medium-cluster](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/df47f9187d6a906cec1218979f080c5f/Optics-oval-medium-cluster.png)

When increasing the minpoints to much the result gets worse. In general we can assume this happens when you take more minpoints than are inside a specific shape. How many points are in a shape can only be defined by trail and error. 

#### Min points three circles ####
##### Medium Circle #####
With steepness 0.02 and min points 30 the following reachability plot is created. 

![Optics-circle-medium-blob3-reachability](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/ad4670d510f7fc27f396a1b3734aed78/Optics-circle-medium-blob3-reachability.png)

At 38 then only the yellow cluster appears and at 39 the blue and yellow appears again. Concluding from this we can say that everytime a new steepness cut is done, and this can be everytime different and in creasing the minpoints does not always decrease the amount of clusters. 
At minpoints 40 the yellow cluster even changed from valley. 

![Optics-circle-medium-blob3-reachability-2](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/65b391e7a44746963353a412fd71ea1f/Optics-circle-medium-blob3-reachability-2.png)

With a steepness of 0.01 and minpoints 100 we can find the following clusters

![optic-blob3-medium-low-steepness](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/80a7edd79b9481c709f95c8bdde84890/optic-blob3-medium-low-steepness.png)

With the small oval at steepness 0.09 the first small cluster is detected. 
At 0.06 more clusters are detected.  The increasing of min points so far does not seem to help by doing this only the amount of clusters reduces. 

![Optics-oval-blob3-small](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/ce921ca8905bd38b69f3d26cf47bc75d/Optics-oval-blob3-small.png)

At 0.02 with a amount of min points of 35 the best two big clusters seen here above can be visualized. At a min points of 70 three bigger clusters appear with their other three clusters in it. 

![Optics-oval-blob3-small-2](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/9cf34b03993595668020dc01734eb595/Optics-oval-blob3-small-2.png)


##  Takeaways circle  ##

* **An optimal steepness seems to lie between 0,07 and 0,17**
* **The epsilon can be found quick with one look to the reachability points**
* **When a cluster looks similar to a cluster seen before it is easier to find the other clusters**
* **When circles overlap it is not possible to find the clusters again, but by optimizing the epsilon and steepness the core of the cluster can be found**

##  Takeaways ovals ##
* **when you try a low steepness like 0,02 you are likely to find many clusters**
* **The optimal steepness for ovals  seems to lie  between 0,02 and 0,04, the steepness thus becomes more sensitive when using ovals and there is also no range for the steepness**
* **The increasing of the minpoints can optimise the cluster results, this by decreasing the amount of clusters in the bigger cluster, however when chosen to big everything will become one and then noise.**

## Analysis step 1 (blob 2 circles/ovals)##

### Circle Large ###

In the beginning we can see everything in one cluster and by the reachability plot we can determine better parameter

![Optics-circle-large-reachability](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/5ead73e36bf4ffab5e7ed01deeb69678/Optics-circle-large-reachability.png)

The first observation we can do is that the epsilon is around 0.35. The Minpoints are put around 15. The steepness we first still have to guess and we choose 0.33 for steepnessxi. This turned out to be everything included in one cluster. 

The second attempt is 0.11. Here we can clearly see the two rightly defined clusters. 

Then we try to find for which steepness area the right clusters are found.
For 0.01 - 0.06 there are a lot of small clusters found. After this the clusters are found. 
Since we know 0.33 is wrong we try lower and go for 0.20 this gives one cluster. 
Then we go lower and we find at steepness 0.17 two clusters. 
At the higher steepness (0.99) still one cluster is found)

So for an optimal result the steepness lies between 0.07 and 0.17. 

###  Circle Medium ###

for the circle medium we will first choose the same settings to find the cluster, but a different steepness of 0.11. Here we can see from the reachability plot that epsilon can be a little smaller to 0.31.

![Optics-circle-medium](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/1616b91ec90e4cb0bca70448e21bce37/Optics-circle-medium.png)

We know try to find the steepness area for which the right clusters are found.
Since last time it was 0.07 we now try for 0.05, here  we find multiple clusters, so this is not optimal. 
For 0.06 we find the two clusters. Now the assumption is that we will find for 0,16 also two clusters and this is correct. 
For 0.17 we find again 1 cluster. So we can here see that we can find the range after about five tries.

### Circle small ###

Here we try first the same settings as in the medium circle. The observation here is that the clusters aren't recognized and there is one big cluster. When we try to put the steepness lower to 0.09 we still find no cluster. At 0.05 two clusters are found, but not the two big noise clusters. 0.02 until 0.04 give a lot of small clusters. So we are now assuming that playing with steepness 0,05 will make a better result. Our first assumption would be to increase the amount of minpoints. So we increased it to 50 and the result is only one cluster. Just as with 20 minpoints. Now with 10 min points we find a lot of clusters.
Second assumption is changing the epsilon. 

![Optics-circle-small-reachability](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/edd74c8473e22f7d5dd7ce068ce218c6/Optics-circle-small-reachability.png)

By experimenting we found that it is not possible to make the clusters bigger, but with changing the epsilon it is possible to highlight the cluster centers. By doing this the core of the two different circles can be found. We see in the reachability plot above that the cut of the two circles happens around 0.11 so that is the epsilon we tried. 

![Optics-circle-small-cluster](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/181e84b5a835c124ec45de4ae6ba1b6f/Optics-circle-small-cluster.png)

##  Takeaways circle  ##

* **An optimal steepness seems to lie between 0,07 and 0,17**
* **The epsilon can be found quick with one look to the reachability points**
* **When a cluster looks similar to a cluster seen before it is easier to find the other clusters**
* **When circles overlap it is not possible to find the clusters again, but by optimizing the epsilon and steepness the core of the cluster can be found. By optimising the minpoints the core can be made so that only the outer points are left out.**

## Ovals ##

### Ovals Large###
To test the ovals we first take the settings from the previous circle test. Here we take as Steepness 0,11, MinPoints 15 and Epsilon 0,5, with this epsilon value we most of the time get the whole reachability.

![Optics-circle-large-reachability](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a5cc9210ea3389dfa271c302ecf42636/Optics-circle-large-reachability.png)

Here we see in the reachability plot that the steepness value does not catch all the clusters. So we try a different steepness value of 0.04, here we detect many clusters and we detect the three big shapes of clusters. 

![Optics-oval-large-cluster](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/656e80e5e02709b6346224f3effd3bce/Optics-oval-large-cluster.png)

When we try 0.05 the upper two clusters are blended together. So we need to optimize this, this can be achieved by increasing the min points. When we increased the minpoints to 40. Three perfect clusters where found. The strange thing here is that in the red cluster there is at the corner a blue point. If we look to the yellow cluster we also see two orange points. For us it is unclear how this is possible. 

![Optics-oval-large-perfect](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/326d9b700f4c524f8c3ef7f9fed150c4/Optics-oval-large-perfect.png)

### Ovals medium###

For the ovals medium we again started with 0.04 and we could detect  the two perfect shapes. 

![optics-blob2-medium-oval](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/896e14e765c786f803d37796c7008350/optics-blob2-medium-oval.png)

### Oval small###

For the oval small we start with the settings 0,04 steepness, epsilon 0,5 and minpoints 15. This produces the one cluster with a lot of smaller clusters inside, so we take a lower steepness of 0,03. This produces the same result. 
The best oval small seems to be gained for a steepness of 0,02.

![Optics-oval-small](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/ecb721bf9c05a4560b73680990730579/Optics-oval-small.png)

When the amount of minpoints here is increased the result doesn't improve. There are some bigger clusters found, but at 30 min points most still have smaller clusters in them. Making it to 40 let's one cluster disappear. With 36 Minpoints as well, so the best result here seems to be 35 min points. 

With a steepness of 0.01 and an amount of 50 Minpoints to reduce the amount of clusters there also seems to be a good result. 

![Optics-oval-small-cluster001](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/f04b1e1363b4e361eca7954215576458/Optics-oval-small-cluster001.png)

Increasing the Minpoints or lowering them makes the result worse. 
 
##  Takeaways ovals ##
* **when you try a low steepness like 0,02 you are likely to find many clusters**
* **The optimal steepness for ovals  seems to lie  between 0,02 and 0,04, the steepness thus becomes more sensitive when using ovals and there is also no range for the steepness**
* **The increasing of the minpoints can optimise the cluster results, this by decreasing the amount of clusters in the bigger cluster, however when chosen to big everything will become one and then noise.**

## Step 2 blob 3 circles/ovals ##

## Circles ##

### Large circle ###
At the settings of 0.33 for steepness and min points 15 everything is in one cluster. 
At a steepness of 0.15 there is one circle separate from the other two.
For a steepness of 0.11 there are three clusters are identified.

![Optics-circle-large-cluster-blob3](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a43b9c9811309fd9959e0bed8b72c7fa/Optics-circle-large-cluster-blob3.png)

At 0,01 many clusters are identified. At 0,02-0,03 the big clusters are identified with some smaller in them. At 0,04 we see that one cluster identifies its outer points and one identifies its inner clusters. Here we see that the steepness influences both the core as the outer points. 

![Optics-circle-large-circles-cluster-blob3-outer_and_inner_points](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/db5444f46b39456064ae12210c08ccdf/Optics-circle-large-circles-cluster-blob3-outer_and_inner_points.png)

At 0,01 many clusters are identified. At 0,02-0,03 the big clusters are identified with some smaller in them. At 0,04 we see that one cluster identifies its outer points and one identifies its inner clusters. Here we see that the steepness influences both the core as the outer points. 

### Medium circle ###

For the circle medium we tried first a steepness of 0.11 and min points 15. Here the result is everything in one cluster. Just as 0.10-0.07. At 0.06 and 0.05 two small cluster are found. 
At 0.04 -0.02 more small clusters are found. With steepness 0.02 and min points 30 the following reachability plot is created. 

![Optics-circle-medium-blob3-reachability](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/ad4670d510f7fc27f396a1b3734aed78/Optics-circle-medium-blob3-reachability.png)

At 38 then only the yellow cluster appears and at 39 the blue and yellow appears again. Concluding from this we can say that everytime a new steepness cut is done, and this can be everytime different and in creasing the minpoints does not always decrease the amount of clusters. 
At minpoints 40 the yellow cluster even changed from valley. 

![Optics-circle-medium-blob3-reachability-2](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/65b391e7a44746963353a412fd71ea1f/Optics-circle-medium-blob3-reachability-2.png)

### Small circle ###

We start with the standard setting of 0.11 steepness and min points 15. Here we find only one cluster. At 0.06 the first small cluster inside all the points appears. 
At 0.02 more small clusters appear. When then increasing the min points to 30 all these clusters disappear, but there is no big cluster found. At min points 20 one circle can kinda be detected. 

![Optics-circle-small-cluster-blob3](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/336ce633ee9bf14060008c4b035e5117/Optics-circle-small-cluster-blob3.png)

## Takeaway circles ##

* ** In a small circle no good results are detected. Only the core can be detected by elki at a very low steepness and a low minpoints. This depends on the size on the cluster, but in our case with a size of 70 for a circle the minpoints where put at 20.**
* **The min points can influence the circles found, but a strange thing here is that a cluster detected can also change from valley, this is something that we before did not expect.**

## Ovals ##

### Large oval ###

At 0.11 steepness and 15 min points no clusters appear, everything is one cluster. When using 0.01-0.03 many clusters appear. At 0.05 the two upper clusters are one big cluster. At 0.04 there are many clusters, So we increase the amount of min points. At minpoints 20 the first circle is found with no sub clusters. At 25 min points the second, at 40 the third. The clusters then look like:

![Optics-Oval-large-cluster-blob3](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/7bae6079a944e838bf17c346b59fa679/Optics-Oval-large-cluster-blob3.png)

### Medium oval ###

To test the ovals we now know some results from the last oval test and we can use it, so we adjust the steepness to 0.05 and still use the MinPoints 15 and Epsilon 0.5, with this epsilon value we most of the time get the whole reachability.

![Optics-oval-medium-reachability](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/4091724f52db476b4ad43e410ad6ca05/Optics-oval-medium-reachability.png)

We know take a higher Minpoint number. The first try will be Minpoints 40. Here we can see less smaller clusters and the first valley is completely one cluster, which is good.  Increasing the number of Minpoints to 60 makes the cluster the bottom left and right merge, so we choose minpoints 50. Here there are however still some things to improve. There are some outer points clustered wrong in between the last two valleys (the points with highest epsilon) and the blue and orange cluster try to merge together. 

![Optics-oval-medium-reachability2](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/81a52a74f69a34fc832301f840af18dc/Optics-oval-medium-reachability2.png)

![Optics-oval-medium-cluster](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/df47f9187d6a906cec1218979f080c5f/Optics-oval-medium-cluster.png)

Changing the epsilon adds some noise, but it doesn't improve the results much.  When we change the steepness, making it higher makes everything noise. If we make it lower it creates between the bottom right and high cluster a small cluster, which seems somewhat better, but it also creates two more separate clusters in the bottom left, which doesn't look better.

![Optics-oval-medium-cluster2](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/497c3e92f9388a49bbe80dc50704fee0/Optics-oval-medium-cluster2.png)


First we tried 0.08 this gives the upper two ovals together and the bottom one. At 0.07 with min points 15 the bottom one has two small outer clusters and the upper two ovals are now separate a cluster. When increasing the min points to 20 one can be removed. With 20 min points we can see something interesting, the points that look outer points are actually the main clusters and the three ovals are inside of it. 

![Optics-oval-medium-blob3-clusters](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/8e9069196b9e174dfd11d979cff8f367/Optics-oval-medium-blob3-clusters.png)

With 22 the upper clusters are together again.

For 0.06 and 0.05 and 25 min points we have the three clusters.

![Optics-oval-blob3-medium](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/eb51dbb89532bc67cb0f4fa1d87cac50/Optics-oval-blob3-medium.png)

At 0.03 the clusters are detected and the few outer points that can be seen at the blue cluster are above have this time a separate cluster.  Also inbetween the two upper ovals are these outer points.
The same result is for 0.02

### Small oval ###

With the small oval at steepness 0.09 the first small cluster is detected. 
At 0.06 more clusters are detected.  The increasing of min points so far does not seem to help by doing this only the amount of clusters reduces. 

![Optics-oval-blob3-small](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/ce921ca8905bd38b69f3d26cf47bc75d/Optics-oval-blob3-small.png)

At 0.02 with a amount of min points of 35 the best two big clusters seen here above can be visualized. At a min points of 70 three bigger clusters appear with their other three clusters in it. 

![Optics-oval-blob3-small-2](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/9cf34b03993595668020dc01734eb595/Optics-oval-blob3-small-2.png)

## Takeaway ovals ##

* **For the large and the medium perfect ovals can be found.**

##Complex dataset##
The smiley gave for a epsilon of 1 a  steepness of 0.04 and minpoints of 32
![smiley](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/cef32a2a482f0ebb948a884d026b7ba6/smiley.png)

For four dense clusters the best result could be reached with epsilon 1 steepness 0.06 and minpoints 40
![dense4](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/1f53a295645c85b61894d7d33d2391f6/dense4.png)
