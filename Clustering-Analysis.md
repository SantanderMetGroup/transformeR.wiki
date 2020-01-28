## Clustering Analysis

The aim of Clustering Analysis is to create subgroups that will contain observations as similar as possible to each other within a given group of observations. The clustering techniques can be used in Circulation Weather Typing. Circulation types (CTs) and Weather types (WTs) form one of the basic methods of classifying atmospheric circulation patterns in synoptic climatology. CTs refers to clusters of variables at atmospheric level and WTs refers to clusters of variables at surface level.

The function `clusterGrid` allows doing Clustering Analysis following any of this [clustering algorithms](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms): 
* [**_K-means_**](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms#k-means)
* [**_Hierarchical_**](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms#hierarchical)
* [_**SOM**_  (Self-Organized Maps)](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms#som)
* [_**Lamb WTs**_](https://github.com/SantanderMetGroup/transformeR/wiki/Clustering-Algorithms#lamb-weather-types)

The grid with the observations inputted to this function can be a multimember multigrid. When doing clustering analysis of multiple variables, the function make use of `scaleGrid` before applying the chosen algorithm in order to obtain a proper result. 

The function may be useful for [Circulation Weather Types analysis and prediction](https://github.com/SantanderMetGroup/transformeR/wiki/Circulation-Weather-Typing). In addition to input an unique `grid`, the function allows to make clustering analysis of a second multimember multigrid inputted referring to the first grid. This new grid (`newdata`) may contain the same atmospheric variables as `grid` and cover a different time frame, i.e. future dates, in order to do Circulation typing in the future. It is also possible to do Weather typing if surface variables are inputted (`y`) and cover the same time frame as the reference input grid. 

The C4R grid returned as output will be either the reference grid or the `newdata / y`, containing the clustering analysis results saved as attributes. Centroids of clusters from input grid (attribute `centroids`) and the days corresponding to each cluster (attribute `index`) may have special interest. 






