
### Creating a multigrid from existing grids

An object formed by two or more variables sharing a common spatial grid and time span is termed a **multigrid**. The constructor `makeMultiGrid` allows creating a multigrid from a collection of grids. The spatial and temporal consistency of the different grids must be checked by the user, which can resort to the `interpGrid` and `getGrid` methods to this aim. Otherwise, the function will stop raising an error.

```r
data(NCEP_Iberia_tas)
data(NCEP_Iberia_tp)
example.mg <- makeMultiGrid(NCEP_Iberia_tas, NCEP_Iberia_tp)
```

Note the behaviour of `plotMeanGrid` when a multigrid is given as input:

```r
plotMeanGrid(example.mg)
```

![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation1.png)

For a more sophisticated plotting of grids in `transformeR`, functions `plotClimatology` and `climatology` are used (see section [2.2.Grid aggregation](https://github.com/SantanderMetGroup/transformeR/wiki/Grid-aggregation)).

```r
tas.clim <- climatology(NCEP_Iberia_tas, list(FUN = "mean", na.rm = T))
tp.clim <- climatology(NCEP_Iberia_tp, list(FUN = "mean", na.rm = T))
example.mg.clim <- makeMultiGrid(tas.clim, tp.clim)
plotClimatology(example.mg.clim, backdrop.theme = "countries")

```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation1.1.png)

The data structure of a multigrid incorporates a new dimension in the `Data` array, labelled `var`, along which the different variables composing the multigrid are stacked:

```r
str(example.mg$Data)
 
## num [1:2, 1:903, 1:7, 1:9] 16.1 1 18.6 1 19.5 ...
## - attr(*, "dimensions")= chr [1:4] "var" "time" "lat" "lon"
```

The opposite operation (i.e. extracting a variable from a multigrid), can be done with function `subsetGrid` (see section [2.3. Grid subsetting](https://github.com/SantanderMetGroup/transformeR/wiki/Grid-subsetting)).

```r
tas <- subsetGrid(example.mg, var = "tas")

```
Go to section [Spatio-temporal subsetting](https://github.com/SantanderMetGroup/transformeR/wiki/Spatio-temporal subsetting) for more examples of data subsetting.

***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/transformeR/wiki)

