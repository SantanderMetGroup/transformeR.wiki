## Clustering Analysis
### Kmeans:
`data(NCEP_Iberia_psl, package = "transformeR")`
`clusters<- clusterGrid(NCEP_Iberia_psl, type="kmeans", centers=10, iter.max=1000)`
`mg <- cluster2plot(clusters)`
`require(visualizeR)`
`spatialPlot(mg, backdrop.theme = "coastline", rev.colors = TRUE, main="PSL Clusters from NCEP Iberia (Kmeans)", layout = c(2,ceiling(attr(clusters, "centers")/2)), as.table = TRUE)`

