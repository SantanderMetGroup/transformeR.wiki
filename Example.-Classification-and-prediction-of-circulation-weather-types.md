## Analysis and Prediction of Circulation Weather Types (CWTs)

This is a working example of the application of analysis and prediction of CTs and WTs. In the next example, the clusters of a subset of the GCM CMIP5 dataset will be firstly obtained, considering the Sea Pressure Level (`psl`), Near-Surface Air Temperature (`tas`) and Specific Humidity at a height of 850m (`hus850`) over the Iberia peninsula in the period of 1983-2002 (arg. `grid`). This will constitute a training Circulation Typing process. Later on, the clusters of the same subset of the GCM CMIP5 but in the future time domain 2081-2100 (arg. `newdata`) will be calculated referring to the first mentioned multigrid. With this, the CTs of Iberia peninsula in the future time domain can be predicted, and it can be analyzed the change of the frequency of appearance of each CT considering both time domains. 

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
```r
str(clusters.future)
# List of 4
# $ Variable:List of 2
# ..$ varName: chr [1:3] "pr" "tas" "hus@850"
# ..$ level  : num [1:3] NA NA 850
# ..- attr(*, "use_dictionary")= chr [1:3] "FALSE" "FALSE" "FALSE"
# ..- attr(*, "description")= chr [1:3] "Precipitation" "Near-Surface Air Temperature" "Specific Humidity"
# ..- attr(*, "units")= chr [1:3] "kg m-2 s-1" "K" "1"
# ..- attr(*, "longname")= chr [1:3] "pr" "tas" "hus"
# ..- attr(*, "daily_agg_cellfun")= chr [1:3] "none" "none" "none"
# ..- attr(*, "monthly_agg_cellfun")= chr [1:3] "none" "none" "none"
# ..- attr(*, "verification_time")= chr [1:3] "DD" "DD" "DD"
# $ Data    : num [1:3, 1, 1:1804, 1:8, 1:11] 2.01e-06 2.93e+02 6.49e-03 3.24e-07 2.94e+02 ...
# ..- attr(*, "dimensions")= chr [1:5] "var" "member" "time" "lat" ...
# $ xyCoords:List of 2
# ..$ x: num [1:11] -9.84 -8.44 -7.03 -5.62 -4.22 ...
# ..$ y: num [1:8] 34.3 35.7 37.1 38.5 39.9 ...
# ..- attr(*, "projection")= chr "LatLonProjection"
# ..- attr(*, "resX")= num 1.41
# ..- attr(*, "resY")= num 1.4
# $ Dates   :List of 3
# ..$ :List of 2
# .. ..$ start: chr [1:1804] "2080-12-01 12:00:00 GMT" "2080-12-02 12:00:00 GMT" "2080-12-03 12:00:00 GMT" "2080-12-04 12:00:00 GMT" ...
# .. ..$ end  : chr [1:1804] "2080-12-01 12:00:00 GMT" "2080-12-02 12:00:00 GMT" "2080-12-03 12:00:00 GMT" "2080-12-04 12:00:00 GMT" ...
# ..$ :List of 2
# .. ..$ start: chr [1:1804] "2080-12-01 12:00:00 GMT" "2080-12-02 12:00:00 GMT" "2080-12-03 12:00:00 GMT" "2080-12-04 12:00:00 GMT" ...
# .. ..$ end  : chr [1:1804] "2080-12-01 12:00:00 GMT" "2080-12-02 12:00:00 GMT" "2080-12-03 12:00:00 GMT" "2080-12-04 12:00:00 GMT" ...
# ..$ :List of 2
# .. ..$ start: chr [1:1804] "2080-12-01 12:00:00 GMT" "2080-12-02 12:00:00 GMT" "2080-12-03 12:00:00 GMT" "2080-12-04 12:00:00 GMT" ...
# .. ..$ end  : chr [1:1804] "2080-12-01 12:00:00 GMT" "2080-12-02 12:00:00 GMT" "2080-12-03 12:00:00 GMT" "2080-12-04 12:00:00 GMT" ...
# - attr(*, "dataset")= chr "http://meteo.unican.es/tds5/dodsC/cmip5/CNRM-CERFACS/CNRM-CM5/rcp85/day/cnrm-cerfacs_cnrm-cm5_rcp85_r1i1p1.ncml"
# - attr(*, "R_package_desc")= chr "loadeR-v1.4.0"
# - attr(*, "R_package_URL")= chr "https://github.com/SantanderMetGroup/loadeR"
# - attr(*, "R_package_ref")= chr "http://dx.doi.org/10.1016/j.cliser.2017.07.001"
# - attr(*, "source")= chr "User Data Gateway"
# - attr(*, "URL")= chr "<http://meteo.unican.es/trac/wiki/udg>"
# - attr(*, "cluster.type")= chr "kmeans"
# - attr(*, "centers")= int 25
# - attr(*, "index")= int [1:1804] 15 3 3 3 3 22 22 22 22 24 ...
# - attr(*, "centroids")= num [1:25, 1:264] -0.44518 -0.41921 -0.17328 0.2985 0.00932 ...
# - attr(*, "withinss")= num [1, 1:25] 5382 4368 6809 4807 7890 ...
# - attr(*, "betweenss")= num [1, 1] 279409
```

