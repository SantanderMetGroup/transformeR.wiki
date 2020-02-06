## Analysis and Prediction of Circulation Weather Types (CWTs)

This is a working example of the application of analysis and prediction of CTs and WTs. In the next example, the clusters of a subset of the GCM CMIP5 dataset will be firstly obtained, considering the Sea Pressure Level (`psl`), Near-Surface Air Temperature (`tas`) and Specific Humidity at a height of 850m (`hus850`) over the Iberia peninsula in the period of 1983-2002 (arg. `grid`). This will constitute a training Circulation Typing process. Later on, the clusters of the same subset of the GCM CMIP5 but in the future time domain 2081-2100 (arg. `newdata`) will be predicted referring to the training analysis. With this, the CTs of Iberia peninsula in the future time domain can be predicted, and it can be analyzed the change of the frequency of appearance of each CT considering both time domains. 

```r
#Data for training 
grid <- makeMultiGrid(CMIP5_Iberia_pr, CMIP5_Iberia_tas, CMIP5_Iberia_hus850)
#Data for prediction
newdata <- makeMultiGrid(CMIP5_Iberia_pr.rcp85, CMIP5_Iberia_tas.rcp85, CMIP5_Iberia_hus850.rcp85)
```
All the used datasets are included in `transformeR` package. Now that `grid` and `newdata` inputs are ready, the clustering analysis for historical and future datasets can be performed. It is considered `centers = 25` for the example: 
```r
clusters.hist <- clusterGrid(grid = grid, type = "kmeans", centers = 25, iter.max = 10000, nstart = 10)
clusters.future <- clusterGrid(grid = grid, newdata = newdata, type = "kmeans", centers = 25, iter.max = 10000, nstart = 10)
```
The output of `clusterGrid` can be seen with `str`. Attributes like `centroids` and `index` at the end of the outputted list may have special attention. 

