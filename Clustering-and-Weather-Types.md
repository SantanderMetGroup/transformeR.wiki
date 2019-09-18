## Clustering Analysis

The Clustering Analysis consists on making subgroups within a given group of observations. The aim of this analysis is to create subgroups that will contain observations as similar as possible to each other. There are some clustering techniques, i.e., **_K-means_**, **_Hierarchical_**  or _**SOM**_  (Self-Organized Maps). 

The function `clusterGrid` allows doing Clustering Analysis following one of the three algorithms mentioned. The grid with the observations inputted to this function can be also a multigrid or a multimember multigrid. The new C4R grid outputted will contain the clusters created in the dimension 'time'.

### Kmeans:



```r
data(NCEP_Iberia_psl, package = "transformeR")
```
```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="kmeans", centers=10, iter.max=1000)  
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
```
```r
mg <- cluster2plot(clusters)
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
  # Warning message:
  # Argument 'members' was ignored: Input grid is not a multimember grid object
require(visualizeR)
spatialPlot(mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Kmeans)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
```
![](https://github.com/juanferngran/transformeR/blob/ana-devel/man/example/clustering_kmeans.png)

### Hierarchical:

```r
clusters<- clusterGrid(NCEP_Iberia_psl, type="hierarchical")
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
```
```r
mg <- cluster2plot(clusters)
  # NOTE: Variable subsetting was ignored: Input grid is not a multigrid object
  # Warning message:
  # Argument 'members' was ignored: Input grid is not a multimember grid object 
spatialPlot(mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Hierarchical)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)
```

![](https://github.com/juanferngran/transformeR/blob/ana-devel/man/example/clustering_hierarchical.png)

### SOM:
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
![](https://github.com/juanferngran/transformeR/blob/ana-devel/man/example/clustering_SOM.png)
