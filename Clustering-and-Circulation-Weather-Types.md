## Clustering Analysis

The aim of Clustering Analysis is to create subgroups that will contain observations as similar as possible to each other within a given group of observations. The clustering techniques can be used in Circulation Weather Typing. Circulation types (CTs) and Weather types (WTs) form one of the basic methods of classifying atmospheric circulation patterns in synoptic climatology. CTs refers to clusters of variables at atmospheric level and WTs refers to clusters of variables at surface level.

The function `clusterGrid` allows doing Clustering Analysis following any of this clustering algorithms: **_K-means_**, **_Hierarchical_**, _**SOM**_  (Self-Organized Maps) and _**Lamb WTs**_. The grid with the observations inputted to this function can be a multimember multigrid. The function also allows to make clustering analysis of a second multimember multigrid inputted referring to a first grid. This new grid may have a different time-dimension frame (`newdata`) or may have the same time-dimension frame (`y`) as the reference input grid. 

The C4R grid returned as output will be either the reference grid or the `newdata / y`, containing the clustering analysis results saved as attributes. Centroids of clusters from input grid (attribute `centroids`) and the days corresponding to each cluster (attribute `index`) may have special interest. 

### K-means:

The aim of K-means algorithm is to obtain the minimum distance between observation within the same subgroup. This algorithm requires the _K_ number of clusters (argument `centers`) to be provided (no default). Otherwise, the function will stop raising an error. An important feature of K-means is that it uses random initialization in order to obtain the clusters, so the result can slightly vary on the centroids and different clusters order will be obtain every time k-means is run. An example of doing clustering analysis using K-means in `clusterGrid` is provided:

```r
data(NCEP_Iberia_psl, package = "transformeR")
```
A re-analysis of the Sea Pressure Level over the Iberia peninsula will be used as Dataset in order to obtain 10 CTs (the clusters): 
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="kmeans", centers=10, iter.max=1000)
```
After that, the centroids of the CTs can be plotted by using `spatialPlot`, a function in `visualizeR`, if we first process the output of `clusterGrid` by using `subsetGrid` as follows:
```r
cts <- lapply(1:attr(clusters, "centers"), function(x) {
  climatology(subsetGrid(clusters, cluster = x))})

#A list of grids with K elements was created and CTs centroids are now located in time-dimension of the grids
#"makeMultiGrid" can be used to create a multigrid containing all the elements from the CTs list.

cts.mg <- makeMultiGrid(cts, skip.temporal.check = TRUE)
spatialPlot(cts.mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Kmeans)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)

```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/juan-devel/man/example/clustering_kmeans.png" height="600" />

### Hierarchical:

In contrast to K-means, Hierarchical algorithm doesn't require the number of clusters to be provided. It allows the user either to specify the number of clusters or not. If `centers` is not provided, they are automatically set and the Hierarchical "tree" is cut when the height difference between two consecutive divisions (sorted in ascending order) is larger than the intercuartile range of the heights vector.

In this example, `centers` will not be provided, so the algorithm decides the number of clusters itself:
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="hierarchical")
```
The clusters will be plotted using `spatialPlot`:
```r
clim <- climatology(clusters)
  # [2019-10-31 10:47:51] - Computing climatology...
  # [2019-10-31 10:47:51] - Done.
  
spatialPlot(clim, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Hierarchical)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/juan-devel/man/example/clustering_hierarchical.png" height="450" />


### SOM:

While using the SOM algorithm, the argument `centers` is provided as a two-element vector, indicating the dimensions `{xdim, ydim}` of the grid. Otherwise, by default 48 clusters (8x6) with rectangular topology are obtained.

In this example, SOM is forced to create 10 clusters:
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="som", centers = c(10,1))

clim <- climatology(clusters)
  # [2019-10-31 10:49:48] - Computing climatology...
  # [2019-10-31 10:49:48] - Done.
 
spatialPlot(clim, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (SOM)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/juan-devel/man/example/clustering_SOM.png" height="600" />


### Lamb Weather Types:

Lamb Weather Types (LWTs) is one of the best known and most analysed WTs developed for the British Isles by Lamb (1972)[1]. It is applied to daily sea level pressure and it is classed into one of 27 types. 

In the following example, we use daily sea level pressure from the NCEP1 Reanalysis on 2001-2010 period in order to obtain the LWTs using `clusterGrid`. All data are remotely retrieved from the University of Cantabria User Data Gateway, after login through the THREDDS Access Portal [UDG-TAP](http://meteo.unican.es/udg-tap/home). Note that `loadeR` library from the [climate4R bundle](http://www.meteo.unican.es/climate4r) is used for reading purposes.


```r
library(loadeR)

# UDG-TAP log in
loginUDG(username = "*****", password = "*****")

NCEP_slp_2001_2010 <- loadGridData(dataset = "http://meteo.unican.es/tds5/dodsC/ncepReanalysis1/ncepReanalysis1_4xDaily.ncml", var = "slp", latLim = c(30,70), lonLim = c(-70,10), years = 2001:2010, time="DD", aggr.d="mean") 

clusters<- clusterGrid(NCEP_slp_2001_2010, type="lamb")
```

Plot the spatial distribution of the LWTs:

```r
clim <- climatology(clusters)
  # [2019-10-31 11:18:00] - Computing climatology...
  # [2019-10-31 11:18:01] - Done.

spatialPlot(clim, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP (Lamb WTs)", as.table = TRUE)
```


<img src="https://github.com/SantanderMetGroup/transformeR/blob/juan-devel/man/example/clustering_lamb.png" height="600" />



> [1] Jones, P. D., Harpham, C., & Briffa, K. R. (2013). Lamb weather types derived from reanalysis products. International Journal of Climatology, 33(5), 1129-1139.




