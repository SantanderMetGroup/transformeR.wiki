## Clustering Analysis

The aim of Clustering Analysis is to create subgroups that will contain observations as similar as possible to each other within a given group of observations. The clustering techniques can be used in Circulation Weather Typing. Circulation types (CTs) and Weather types (WTs) form one of the basic methods of classifying atmospheric circulation patterns in synoptic climatology. CTs refers to clusters of variables at atmospheric level and WTs refers to clusters of variables at surface level.

The function `clusterGrid` allows doing Clustering Analysis following any of this [clustering algorithms](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms): 
* [**_K-means_**](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms/_edit#k-means)
* [**_Hierarchical_**](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms/_edit#hierarchical)
* [_**SOM**_  (Self-Organized Maps)](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms/_edit#som)
* [_**Lamb WTs**_](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms/_edit#lamb-weather-types)

The grid with the observations inputted to this function can be a multimember multigrid. The function also allows to make clustering analysis of a second multimember multigrid inputted referring to a first grid. This new grid may have a different time-dimension frame (`newdata`) or may have the same time-dimension frame (`y`) as the reference input grid. 

The C4R grid returned as output will be either the reference grid or the `newdata / y`, containing the clustering analysis results saved as attributes. Centroids of clusters from input grid (attribute `centroids`) and the days corresponding to each cluster (attribute `index`) may have special interest. 






