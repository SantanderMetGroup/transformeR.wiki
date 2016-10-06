
### Regridding/interpolation

Function `interpGrid` performs the interpolation of gridded datasets into a new user-defined grid using bilinear weights or nearest-neighbour methods. In the following, we illustrate the different options that are supported using gridded data from the NCEP/NCAR Reanalysis 1 dataset. Note the the same operation can be done on multimember grids. Optionally, parallelization is supported for bilinear interpolation.

In general, the preferred choice for interpolation is nearest-neighbours, being the default method. If a bilinear interpolation approach is chosen, there are two different algorithm implementations, that can be selected using the argument `bilin.method`:
* The `"akima"` choice (the default when bilinear method is in use) uses `akima::interp`. Faster, but does not support missing data in the input grid.
* The `"fields"` option uses the `fields::interp.surface.grid` algorithm implementation. Much slower than `akima`, but able to handle missing data. 




Grid data:
```r
data(NCEP_Iberia_tas)

plotClimatology(climatology(NCEP_Iberia_tas, list(FUN = mean, na.rm = T)), 
                backdrop.theme = "countries", 
                scales = list(draw = T),
                main = attr(NCEP_Iberia_tas$Variable, "longname"))
```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation7.1.png)

<!--
Station data:
```r
data(VALUE_Iberia_tas)

x <- getCoordinates(VALUE_Iberia_tas)$x
y <- getCoordinates(VALUE_Iberia_tas)$y
plot(x,y, pch = 10, col = "blue")
# Load coastline lines for reference
load(url("http://meteo.unican.es/work/downscaler/aux/wlines.rda"), verbose = TRUE)
lines(wlines)

```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation8.png)
-->


```r
# Bilinear interpolation to a smaller domain centered in Spain using a 0.5 degree resolution
# in both X and Y axes
GtoG <- interpGrid(NCEP_Iberia_tas, 
                           new.coordinates = list(x = c(-10,5,.5), y = c(36,44,.5)),
                           method = "bilinear")

## [2016-02-18 10:47:31] Performing bilinear interpolation... may take a while
## [2016-02-18 10:47:31] Done

plotClimatology(climatology(GtoG, list(FUN = mean, na.rm = T)), 
                backdrop.theme = "countries", 
                scales = list(draw = T),
                main = attr(NCEP_Iberia_tas$Variable, "longname"))

```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation9.1.png)

Note that new attributes "interpolation", "resX" and "resY" indicate that the original data have been interpolated:

```r
attributes(GtoG$xyCoords)

## $names
## [1] "x" "y"
## 
## $projection
## [1] "+proj=longlat +ellps=WGS84 +datum=WGS84 +no_defs +towgs84=0,0,0"
## 
## $resX
## [1] 0.5
## 
## $resY
## [1] 0.5
## 
## $interpolation
## [1] "bilinear"
```

We could use `method = "nearest"` to perform the nearest neighbour interpolation in all the cases of this worked example, for instance:

```r
GtoG <- interpGrid(NCEP_Iberia_tas, 
                           new.coordinates = list(x = c(-10,5,.5), y = c(36,44,.5)),
                           method = "nearest")

## [2016-02-18 10:47:32] Performing nearest interpolation... may take a while
## [2016-02-18 10:47:44] Done

plotClimatology(climatology(GtoG, list(FUN = mean, na.rm = T)), 
                backdrop.theme = "countries", 
                scales = list(draw = T),
                main = attr(NCEP_Iberia_tas$Variable, "longname"))
```

![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation10.1.png)

The `new.coordinates`argument can be filled with an existing grid of other loaded data. We can use function `getGrid`to extract the coordinates:

```r
data(tp_forecast)
par(mfrow = c(1,3))
plotMeanGrid(tp_forecast)
plotMeanGrid(NCEP_Iberia_tas)

# Bilinear interpolation to a smaller domain centered in Spain using a 0.5 degree resolution
# in both X and Y axes
new.coordinates <- getGrid(tp_forecast)
GtoG.new <- interpGrid(NCEP_Iberia_tas, new.coordinates = new.coordinates,
                            method = "bilinear")

## [2016-02-18 10:47:45] Performing bilinear interpolation... may take a while
## [2016-02-18 10:47:45] Done
```

The warning messages indicate that the bounding box of the `new.coordinates` definition is outside the boundaries of the input grid bounding box.

```r
plotMeanGrid(GtoG.new)
par(mfrow = c(1,1))
```
![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation11.png)


<!---
#### From grid to points

```r
new.coordinates <- list(x = VALUE_Iberia_tas$xyCoords[,1], y = VALUE_Iberia_tas$xyCoords[,2])
attr(new.coordinates,"type") <- "location"

GtoP <- interpGrid(NCEP_Iberia_tas, new.coordinates = new.coordinates, method = "bilinear")

## [2016-02-18 10:47:46] Performing bilinear interpolation... may take a while
## [2016-02-18 10:47:47] Done

x <- getCoordinates(GtoP)$x
y <- getCoordinates(GtoP)$y
plot(x, y,  pch = 10, col = "blue")

library(fields)
world(add=TRUE)
```

![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation12.png)


#### From points to grid

```r
new.coordinates <- list(x = NCEP_Iberia_tas$xyCoords$x, y = NCEP_Iberia_tas$xyCoords$y)
# or...
new.coordinates <- getGrid(NCEP_Iberia_tas)

PtoG <- interpGrid(VALUE_Iberia_tas, new.coordinates = new.coordinates, method = "bilinear")

plotMeanGrid(PtoG)
```

![](http://meteo.unican.es/work/transformeR/wiki/figs/Manipulation13.png)

-->


***

[<-- Home page of the Wiki](https://github.com/SantanderMetGroup/transformeR/wiki)
