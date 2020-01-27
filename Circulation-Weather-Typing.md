## Analysis and Prediction of Circulation Weather Types (CWTs)

This is a working example of the application of analysis and prediction of CTs and WTs. In the next example, the clusters of a subset of the GCM CMIP5 dataset will be obtained, considering the Sea Pressure Level (`psl`), , and  over the Iberia peninsula in the period of 1983-2002 (arg. `grid`). Later, the clusters of the same subset of the GCM CMIP5 but in the future time domain 2081-2100 (arg. `newdata`) will be calculated referring to the first mentioned multigrid. With this, the CTs of Iberia peninsula in the future time domain can be predicted, and it can be analyzed the change of the frequency of appearance of each CT considering both time domains. 

```r
grid <- makeMultiGrid(CMIP5_Iberia_pr, CMIP5_Iberia_tas, CMIP5_Iberia_hus850)
newdata <- makeMultiGrid(CMIP5_Iberia_pr.rcp85, CMIP5_Iberia_tas.rcp85, CMIP5_Iberia_hus850.rcp85)
```
All the used datasets are included in `transformeR` package. Now that `grid` and `newdata` inputs are ready, we can perform the clustering analysis: 
```r
clusters <- clusterGrid(grid = grid, newdata = newdata, type = "kmeans", centers = 100, iter.max = 10000, nstart = 1)
```