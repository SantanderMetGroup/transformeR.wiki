## Clustering Analysis

The aim of Clustering Analysis is to create subgroups that will contain observations as similar as possible to each other within a given group of observations. The clustering techniques can be used in Weather Typing. Weather types (WTs) form one of the basic methods of classifying atmospheric circulation patterns in synoptic climatology. 

The function `clusterGrid` allows doing Clustering Analysis following any of this clustering algorithms: **_K-means_**, **_Hierarchical_**, _**SOM**_  (Self-Organized Maps) and _**Lamb WTs**_. The grid with the observations inputted to this function can be a multimember grid. The new C4R grid outputted will be a multigrid containing the clusters created in the dimension 'var'.

### K-means:

The aim of K-means algorithm is to obtain the minimum distance between observation within the same subgroup. Its main feature is that the number of clusters (argument `centers`) needs to be provided (no default). Otherwise, the function will stop raising an error. An example of doing clustering analysis using K-means in `clusterGrid` is provided:

```r
data(NCEP_Iberia_psl, package = "transformeR")
```
A re-analysis of the Sea Pressure Level over the Iberia peninsula will be used as Dataset.
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="kmeans", centers=10, iter.max=1000)
```
After that, the clusters can be plotted by using `spatialPlot`, a function in `visualizeR`:
```r
clim <- climatology(clusters)
  # [2019-10-31 10:32:51] - Computing climatology...
  # [2019-10-31 10:32:51] - Done.

require(visualizeR)
spatialPlot(clim, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Kmeans)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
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
```
```r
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

