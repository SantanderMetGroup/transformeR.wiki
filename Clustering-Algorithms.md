### K-means:

The aim of K-means algorithm is to obtain the minimum distance between observation within the same subgroup. This algorithm requires the _K_ number of clusters (argument `centers`) with no default. The K-means algorithm uses random initialization in order to obtain the clusters, so different centroid coordinates and cluster ordering will be obtained at each realization. These and other additional features of the K-means algorithm can be handled and tuned by passing `clusterGrid` the specific arguments of the `kmeans` function of the R package `stats`. An exmaple is next provided:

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
visualizeR::spatialPlot(cts.mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Kmeans)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)

```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/juan-devel/man/example/clustering_kmeans.png" height="600" />

### Hierarchical:

In contrast to K-means, Hierarchical algorithm doesn't require the number of clusters to be provided. It allows the user either to specify the number of clusters or not. If `centers` is not provided, they are automatically set and the Hierarchical "tree" is cut when the height difference between two consecutive divisions (sorted in ascending order) is larger than the intercuartile range of the heights vector.

In this example, `centers` will not be provided, so the algorithm decides the number of clusters itself:
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="hierarchical")
```
The clusters will be plotted using `spatialPlot` after processing the data with `subsetGrid` and `makeMultiGrid`:
```r
cts <- lapply(1:attr(clusters, "centers"), function(x) {
  climatology(subsetGrid(clusters, cluster = x))})
cts.mg <- makeMultiGrid(cts, skip.temporal.check = TRUE)
visualizeR::spatialPlot(cts.mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Hierarchical)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)

```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/juan-devel/man/example/clustering_hierarchical.png" height="450" />


### SOM:

While using the SOM algorithm, the argument `centers` is provided as a two-element vector, indicating the dimensions `{xdim, ydim}` of the grid. Otherwise, by default 48 clusters (8x6) with rectangular topology are obtained.

In this example, SOM is forced to create 10 CTs, that will be plotted later:
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="som", centers = c(10,1))

cts <- lapply(1:attr(clusters, "centers"), function(x) {
  climatology(subsetGrid(clusters, cluster = x))})
cts.mg <- makeMultiGrid(cts, skip.temporal.check = TRUE) 
visualizeR::spatialPlot(cts.mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (SOM)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
```

<img src="https://github.com/SantanderMetGroup/transformeR/blob/juan-devel/man/example/clustering_SOM.png" height="600" />


### Lamb Weather Types:

Lamb Weather Types (LWTs) is one of the best known and most analysed WTs developed for the British Isles by Lamb (1972). It is applied to daily sea level pressure data and 26 different WTs are defined, 10 pure types (NE, E, SE, S, SW, W, NW, N, C and A) and 16 hybrid types (8 for each C and A hybrid). For further information, check Jones et Al. (2013)[1]

In the following example, we use daily sea level pressure from the NCEP1 Reanalysis on 2001-2010 period in order to obtain the LWTs using `clusterGrid`. This dataset is included in `transformeR` package.

```r
data(NCEP_slp_2001_2010, package = "transformeR")

clusters<- clusterGrid(NCEP_slp_2001_2010, type="lamb")

```
Plot the spatial distribution of the LWTs:
```r
cts <- lapply(1:attr(clusters, "centers"), function(x) {
  climatology(subsetGrid(clusters, cluster = x))})
cts.mg <- makeMultiGrid(cts, skip.temporal.check = TRUE)
visualizeR::spatialPlot(cts.mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP (Lamb WTs)", as.table = TRUE)
```


<img src="https://github.com/SantanderMetGroup/transformeR/blob/juan-devel/man/example/clustering_lamb.png" height="600" />



> [1] Jones, P. D., Harpham, C., & Briffa, K. R. (2013). Lamb weather types derived from reanalysis products. International Journal of Climatology, 33(5), 1129-1139. [https://doi.org/10.1002/joc.3498](https://doi.org/10.1002/joc.3498)