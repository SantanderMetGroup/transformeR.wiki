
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
plotClimatology(climatology(sub.Grid, list(FUN = "mean", na.rm = T)), 
                backdrop.theme = "countries", 
                main = attr(sub.Grid$Variable, "longname"))

```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation6.0.png)


#### Members:
If the data is multimember, function `subsetGrid` can also be applied to select some members.

```r
data(S4_Iberia_tas)
sub.mem <- subsetGrid(S4_Iberia_tas, members = c(1, 3, 5,))
plotClimatology(climatology(sub.mem, list(FUN = "mean", na.rm = T))) 

```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation6.1.png)

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/transformeR/wiki)



