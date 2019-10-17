## Clustering Analysis

The Clustering Analysis consists on making subgroups within a given group of observations. The aim of this analysis is to create subgroups that will contain observations as similar as possible to each other. There are some clustering techniques, i.e., **_K-means_**, **_Hierarchical_**  or _**SOM**_  (Self-Organized Maps). 

The function `clusterGrid` allows doing Clustering Analysis following one of the three algorithms mentioned. The grid with the observations inputted to this function can be also a multigrid or a multimember multigrid. The new C4R grid outputted will contain the clusters created in the dimension 'time'.

### K-means:

The aim of K-means algorithm is to obtain the minimum distance between observation within the same subgroup. Its main feature is that the number of clusters (argument `centers`) needs to be provided (no default). Otherwise, the function will stop raising an error. An example of doing clustering analysis using K-means in `clusterGrid` is provided:

```r
data(NCEP_Iberia_psl, package = "transformeR")
```
A re-analysis of the Sea Pressure Level over the Iberia peninsula will be used as Dataset.
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="kmeans", centers=10, iter.max=1000)  
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
```
After that, the clusters can be plotted by using `cluster2plot`, also a function in `transformeR`:
```r
mg <- cluster2plot(clusters)
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
  # Warning message:
  # Argument 'members' was ignored: Input grid is not a multimember grid object
require(visualizeR)
spatialPlot(mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Kmeans)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/devel/man/example/clustering_kmeans.png" height="500" />

### Hierarchical:

In contrast to K-means, Hierarchical algorithm doesn't require the number of clusters to be provided. It allows the user either to specify the number of clusters or not. If `centers` is not provided, they are automatically set and the Hierarchical "tree" is cut when the height difference between two consecutive divisions (sorted in ascending order) is larger than the intercuartile range of the heights vector.

In this example, `centers` will not be provided, so the algorithm decides the number of clusters itself:
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="hierarchical")
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
```
The clusters will be plotted using `cluster2plot`:
```r
mg <- cluster2plot(clusters)
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
  # Warning message:
  # Argument 'members' was ignored: Input grid is not a multimember grid object 
spatialPlot(mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Hierarchical)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/devel/man/example/clustering_hierarchical.png" height="400" />


### SOM:

While using the SOM algorithm, the argument `centers` is provided as a two-element vector, indicating the dimensions `{xdim, ydim}` of the grid. Otherwise, by default 48 clusters (8x6) with rectangular topology are obtained.

In this example, SOM is forced to create 10 clusters:
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="som", centers = c(10,1))
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
```
```r
mg <- cluster2plot(clusters)
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
  # Warning message:
  # Argument 'members' was ignored: Input grid is not a multimember grid object 
spatialPlot(mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (SOM)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/devel/man/example/clustering_SOM.png" height="500" />

