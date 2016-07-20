In this section, we are going to evaluate the different algorithms in the case of noise existence.
For this we are using datasets which contains two dense clusters and a background of less dense noise.
100 noise points
200 points in the upper right cluster
300 points in the bottom left cluster

we change the distance between clusters and the densities of cluster in the different datasets. 

**Test dataset 1**
The distance between the clusters is large and the clusters are pretty dense.
![github](https://assets-cdn.github.com/images/modules/open_graph/github-mark.png)
![github](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a22347d7d516bb42369143f88114d870/ds3_stsc.png)
![ds3_stsc](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a22347d7d516bb42369143f88114d870/ds3_stsc.png)
**STSC : Max # Clusters = 10, K = 7, Similarity Cut = 5**
![ds3_py](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/4e0c64ca7aa520b26fe4063199894521/ds3_py.png)
**OPTICS PY : Min Points = 20, Epsilon = 0.5, Threshol =75**
![ds3_gs](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/eae7a98422401fb0778e790b36492128/ds3_gs.png)
**Gradient Clustering : Min Points = 30, max Epsilon = 10, Angle = 105 **

We can see that the three algorithms detected the two dense clusters but the difference stand with handling the background noise. The best result is given by STSC algorithm and we can see that all the noise is in the same cluster. Gradient clustering tries to build parent clusters and finish by putting the  noise in different clusters. 

**Test dataset 2**
In this second dataset we changed the distance between the clusters to see if it influence the result of the algorithms or not. 
The result that we get are practically the same. 

![ds4_stsc](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/f707597b6b8cd7f4b264eb2e47a4f02f/ds4_stsc.png)
**STSC : Max # Clusters = 10, K = 7, Similarity Cut = 5**
![ds4_py](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/3244d73167d23e22a9ff02c24c4e3c30/ds4_py.png)
**OPTICS PY : Min Points = 20, Epsilon = 0.5, Threshol =75**
![ds4_r](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/e0ce654665d04ef9ccbfd79257abdb4e/ds4_r.png)
**Gradient Clustering : Min Points = 30, max Epsilon = 10, Angle = 105 **

**Test dataset 3**
In this dataset, the distance between the clusters is like the previous dataset but we changed the density of bottom left cluster
![ds5_stsc](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a35e47cf3850344d39486ad846f5a994/ds5_stsc.png)
**STSC : Max # Clusters = 10, K = 7, Similarity Cut = 5**
![ds5_py](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/5e4ee7c8e470bea1605b50993d5790b0/ds5_py.png)
**OPTICS PY : Min Points = 20, Epsilon = 0.5, Threshol =75**
![ds5_r](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/df3a292d20c858d615f6eeaecc319b1f/ds5_r.png)
**Gradient Clustering : Min Points = 30, max Epsilon = 10, Angle = 120 **

**Test dataset 4**
This data set contains a total of 800 points:
100 noise points
200 points in upper right cluster
500 points in bottom left cluster
![stsc_ds6](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/8537b484c5bb8d19126f7cecbe7a22fb/stsc_ds6.png)
**STSC :    Left  Max # Clusters = 10, K = 7, Similarity Cut = 5                    Right   Max # Clusters = 10, K = 10, Similarity Cut = 20**
![optics_py_ds6](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a12b2d238d140bcfb6da9dc9941afb56/optics_py_ds6.png)
**OPTICS PY : Min Points = 20, Epsilon = 0.5, Threshol =75**
![optics_r_ds6](https://gitlab.tubit.tu-berlin.de/a_tidjani/IoSL_Clustering/uploads/a4f2b2e5d8c6fff59a7d99adea58a69f/optics_r_ds6.png)
**Gradient Clustering : Min Points = 30, max Epsilon = 10, Angle = 105 **
