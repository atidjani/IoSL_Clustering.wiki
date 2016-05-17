# OPTICS #

## Introduction ##

Optics creates a ordering of the database representing its density-based clustering structure. It uses a semi automatic way to extract clustering information (arbitrary shaped clusters). 


## Problems with Optics ##

problem with deciding on the steepness found in the paper on Gradient clustering
Create a clustering structure which is close to the one which an
experienced user would manually extract from a given reachability plot.
Detect all kinds of subclusters, including narrowing subclusters.

The t value in gradient clustering is easier to choose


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


## Analysis R Studio txt 5 ##
When testing it with R studio we can see the same result.


[2] Brecheisen, S., Kriegel, H. P., Krőger, P., Pfeifle, M., Schubert, M., & Zimek, A. (2007). Density-based data analysis and similarity search. In Multimedia Data Mining and Knowledge Discovery (pp. 94-115). Springer London.

[3] Zelnik-Manor, L., & Perona, P. (2004). Self-tuning spectral clustering. In Advances in neural information processing systems (pp. 1601-1608).