## Clustering Analysis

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
