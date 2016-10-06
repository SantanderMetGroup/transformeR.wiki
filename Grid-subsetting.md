
Function `subsetGrid` in `transformeR` allows to make subsets of grid data, hence, the needed data can be loaded at once and then make subsets of the geographic domain or the time period creating several objects from the same loaded object.

#### Time period:
```r
data(NCEP_Iberia_tas)
range(NCEP_Iberia_tas$Dates)

## [1] "1990-12-01 GMT" "2000-03-01 GMT"
```

```r
sub.time <- subsetGrid(NCEP_Iberia_tas, years = 1995:1998)
range(sub.time$Dates)

## [1] "1994-12-01 GMT" "1998-03-01 GMT"
```

#### Geographic domain:
```r

data(NCEP_Iberia_tas)
plotClimatology(climatology(NCEP_Iberia_tas, clim.fun = list(FUN = "mean", na.rm = T)),
                backdrop.theme = "countries", 
                scales = list(draw = T))
```

![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation2.1.png)

```r
sub.geo <- subsetGrid(NCEP_Iberia_tas, lonLim = c(-1, 3), latLim = c(39,43))
plotClimatology(climatology(sub.geo, clim.fun = list(FUN = "mean", na.rm = T)),
                backdrop.theme = "countries", 
                scales = list(draw = T))
```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation3.1.png)

`subsetGrid` can be applied to a *multigrid*:

```r
data(NCEP_Iberia_tp)

multi <- makeMultiGrid(NCEP_Iberia_tas, NCEP_Iberia_tp)

plotMeanGrid(multi)
```

![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation4.png)

```r
sub.geo.multi <- subsetGrid(multi, lonLim = c(-1, 3), latLim = c(39,43))
plotMeanGrid(sub.geo.multi)

```

![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation5.png)

#### Grid from a multigrid:

```r

sub.Grid <- subsetGrid(multi, var = "tp")
plotMeanGrid(sub.Grid)

```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation6.png)


#### Member subsetting:
If the data is multimember, function `subsetGrid` can also be applied to select some members.

```r
data(S4_Iberia_tas)
sub.mem <- subsetGrid(S4_Iberia_tas, members = c(1, 3, 5,))
plotClimatology(climatology(sub.mem, list(FUN = "mean", na.rm = T))) 

```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation6.1.png)

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/transformeR/wiki)


```r
print(sessionInfo())

## R version 3.2.3 (2015-12-10)
## Platform: x86_64-pc-linux-gnu (64-bit)
## Running under: Ubuntu 14.04.3 LTS
## 
## locale:
##  [1] LC_CTYPE=en_US.UTF-8          LC_NUMERIC=C                 
##  [3] LC_TIME=es_ES.UTF-8           LC_COLLATE=en_US.UTF-8       
##  [5] LC_MONETARY=es_ES.UTF-8       LC_MESSAGES=en_US.UTF-8      
##  [7] LC_PAPER=es_ES.UTF-8          LC_NAME=es_ES.UTF-8          
##  [9] LC_ADDRESS=es_ES.UTF-8        LC_TELEPHONE=es_ES.UTF-8     
## [11] LC_MEASUREMENT=es_ES.UTF-8    LC_IDENTIFICATION=es_ES.UTF-8
## 
## attached base packages:
## [1] stats     graphics  grDevices utils     datasets  methods   base     
## 
## other attached packages:
## [1] loadeR_0.2-0      loadeR.java_1.1-0 rJava_0.9-8      
## 
## loaded via a namespace (and not attached):
##  [1] lattice_0.20-31 digest_0.6.8    bitops_1.0-6    grid_3.2.3     
##  [5] formatR_1.2     magrittr_1.5    spam_1.3-0      evaluate_0.7   
##  [9] stringi_0.4-1   sp_1.1-0        akima_0.5-12    rmarkdown_0.6.1
## [13] tools_3.2.3     stringr_1.0.0   RCurl_1.95-4.7  maps_3.0.2     
## [17] fields_8.3-6    yaml_2.1.13     abind_1.4-3     htmltools_0.2.6
## [21] knitr_1.10.5

```

