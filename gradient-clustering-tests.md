# Introduction
In this section, we are going to present and discuss the results of the gradient clustering algorithm on different datasets and with different values for its parameters. In the hope to understand better the behavior of the algorithm in different cases and how is influenced by the parameters **MinPts**, **Epsilon**, **W(width)** and **T(angle cos)**.

The gradient clustering extracts the clusters from a reachability plot produced by **OPTICS** algorithm. In one hand, MinPts and Epsilon which are parameters of OPTICS do not influence the gradient clustering directly but determine the quality of the end results. In the other hand, W and T are parameters of the gradient clustering and there values goes into the calculation of the Inflexion Index and Gradient Determinant at each point in the datasets which determines if the point is a start or an end of a cluster.  

# Parameters

## MinPts 
**Reminder:** MinPts is the minimum number of points in the Epsilon neighbor of a point to be considered as a core object. 
Here we are going to discuss the effect of MinPts on the reachability plot and the end result of the gradient clustering. 
![smallcircle30min150angle](/uploads/2bf42e1aeb8b2e39f1ed3d2c609194c8/smallcircle30min150angle.png)
**MinPts = 30, Epsilon = 10, Angle = 150**
![smallcircle5min150angle](/uploads/747eec05673025e8a7a68e93ebb2c84b/smallcircle5min150angle.png)
**MinPts = 5, Epsilon = 10, Angle = 150**
![oval3large30min140angle](/uploads/8f96eaf171131a0d2ada28f32a6b9ddc/oval3large30min140angle.png)
**MinPts = 30, Epsilon = 10, Angle = 140**
![oval3large5min140angle](/uploads/082f0374b6b0762cda5b557bbb467687/oval3large5min140angle.png)
**MinPts = 5, Epsilon = 10, Angle = 140**

Keeping the values of Epsilon and Angle fixed to 10 and 150 resp. we can see clearly the influence of the MinPts value. The first reachability plot(MinPts = 30) is smooth and don't have a lot of fluctuations and the algorithm detected  the two major clusters. 
The second one(MinPts = 5) contains a lot of small valleys and the algorithm detected a lot of small clusters.  

## Epsilon
**Reminder:** Epsilon or maxEpsilon is the maximum distance that if a point doesn't  have  >= MinPts points in its Epsilon neighbor would be considered as not reachable.

If you chose a small value to Epsilon we risk that a lot of points of the dataset would have infinite reachability distance(not reachable) and the gradient clustering gives a bad result in this case.

![ovallarge30min10eps120angle](/uploads/3b23f37f8ab2e82aa8c7113bb5dbc6c5/ovallarge30min10eps120angle.png)
![ovallarge30min100eps120angle](/uploads/ee538190ef451fac91da2cf428e5d990/ovallarge30min100eps120angle.png)
![ovallarge30min06eps120angle](/uploads/cf62c2d6172d473ccfcedde675885680/ovallarge30min06eps120angle.png)

## W(width)
**Reminder:** W is the width between to adjacent point in the reachability plot. 

![w](/uploads/ba456104c51d0409f00d82ecc16ad7ee/w.png)

![circle3large40min130angle](/uploads/7cce141f19c8e53bf53113c7cc319f98/circle3large40min130angle.png)
**W = 0.025, MinPts = 40, Epsilon = 10, Angle = 130**
![circle3large40min165angle](/uploads/4c82e0256c958be4dd4ee6e78ba15329/circle3large40min165angle.png)
**W = 0.1, MinPts = 40, Epsilon = 10, Angle = 165**
![ovalmedium80min136angle](/uploads/079206a67147903346efd9a38fecb32d/ovalmedium80min136angle.png)
**W = 0.025, MinPts = 80, Epsilon = 10, Angle = 136**
![ovalmedium80min172angle](/uploads/aac01c591f798bba2de81cf8a0176826/ovalmedium80min172angle.png)
**W = 0.025, MinPts = 80, Epsilon = 10, Angle = 172**

## Angle(cos angle T)
**Reminder:** The Angle between the vector from the point to its adjacent predecessor and successor.
![angle](/uploads/0eca95ef680ccf358569f1b6341eb37e/angle.png)

By choosing a small value for w(0.025) we arrived to minimize the sensitivity of the algorithm in regard of the change of the angle value but still the angle plays a major role in the end result of the clustering

![circle3large120angle](/uploads/8226bd6e817024de8183cf88da30167e/circle3large120angle.png)
**W = 0.025, MinPts = 80, Epsilon = 10, Angle = 120**
![circle3large130angle](/uploads/8310f720845af88e05bb5064304757ad/circle3large130angle.png)
**W = 0.025, MinPts = 80, Epsilon = 10, Angle = 130**
![circle3large150](/uploads/6109346d49a0cb9beba65dfa04966827/circle3large150.png)
**W = 0.025, MinPts = 80, Epsilon = 10, Angle = 150**
![cirlce3large175](/uploads/41a761115e5e8086545cd6e163d82ece/cirlce3large175.png) 
**W = 0.025, MinPts = 80, Epsilon = 10, Angle = 175**