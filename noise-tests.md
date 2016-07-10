In this section, we are going to evaluate the different algorithms in the case of noise existence.
For this we are using two datasets which contains two dense clusters and a background of less dense noise 

**Test dataset 1**

![ds3_stsc](/uploads/a22347d7d516bb42369143f88114d870/ds3_stsc.png)
**STSC**
![ds3_py](/uploads/4e0c64ca7aa520b26fe4063199894521/ds3_py.png)
**OPTICS PY**
![ds3_gs](/uploads/eae7a98422401fb0778e790b36492128/ds3_gs.png)
**Gradient Clustering**

We can see that the three algorithms detected the two dense clusters but the difference stand with handling the background noise. The best result is given by STSC algorithm and we can see that all the noise is in the same cluster. Gradient clustering tries to build parent clusters and finish by putting the  noise in different clusters. 

**Test dataset 2**
In this second dataset we changed the distance between the clusters to see if it influence the result of the algorithms or not. 
The result that we get are practically the same. 

![ds4_stsc](/uploads/f707597b6b8cd7f4b264eb2e47a4f02f/ds4_stsc.png)
**STSC**
![ds4_py](/uploads/3244d73167d23e22a9ff02c24c4e3c30/ds4_py.png)
**OPTICS PY**
![ds4_r](/uploads/e0ce654665d04ef9ccbfd79257abdb4e/ds4_r.png)
**Gradient Clustering**

**Test dataset 2**
Here, we changed the densities of the clusters.
![ds5_stsc](/uploads/a35e47cf3850344d39486ad846f5a994/ds5_stsc.png)
**STSC**
![ds5_py](/uploads/5e4ee7c8e470bea1605b50993d5790b0/ds5_py.png)
**OPTICS PY**
![ds5_r](/uploads/df3a292d20c858d615f6eeaecc319b1f/ds5_r.png)
**Gradient Clustering**