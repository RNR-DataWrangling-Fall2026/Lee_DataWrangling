# Week 14 Assignment
Jeff Oliver & Ellen Bledsoe

# Assignment Details

### Purpose

The goal of this assignment is to practice working with geospatial
raster and vector data.

### Task

Write R code to successfully answer each question below.

### Criteria for Success

- Code is within the provided code chunks or new code chunks are created
  where necessary
- Code chunks run without errors
- Code chunks have brief comments indicating which code is answering
  which part of the question
- Code will be assessed as follows:
  - Produces the correct answer using the requested approach: 100%
  - Generally uses the right approach, but a minor mistake results in an
    incorrect answer: 90%
  - Attempts to solve the problem and makes some progress using the core
    concept, but returns the wrong answer and does not demonstrate
    comfort with the core concept: 50%
  - Answer demonstrates a lack of understanding of the core concept: 0%
- Any questions requiring written answers are answered with sufficient
  detail

### Due Date

Dec 8 before class

# Assignment Questions

### 1. Working with Raster Data in `terra` (20 pts)

In this exercise, you will work with the same precipitation data as in
class, but this time focus in on the Himalayan region of Asia.

1.  Load in the `terra` package. What version does it say you are using?

2.  Load in the precipitation data (`global_precipitation.tif`). What is
    the EPSG used in these data?

3.  Define a geographic extent object for the Himalayan region.

    The latitude and longitude of the Himalayas are, roughly:

    - Top left: (40.37, 69.33)
    - Bottom right: (26.93, 97.15)

4.  Crop the precipitation data to the Himalayan extent; what are the
    resulting dimensions?

``` r
#a
# install.packages(terra)
library(terra)
```

    Warning: package 'terra' was built under R version 4.4.3

    terra 1.9.11

``` r
packageVersion("terra")
```

    [1] '1.9.11'

``` r
# I am using version 1.9.11

#b
precip <- rast("../data_raw/data_raw/image_files/global_precipitation.tif")
precip
```

    class       : SpatRaster 
    size        : 4320, 8640, 1  (nrow, ncol, nlyr)
    resolution  : 0.04166667, 0.04166667  (x, y)
    extent      : -180, 180, -90, 90  (xmin, xmax, ymin, ymax)
    coord. ref. : lon/lat WGS 84 (EPSG:4326) 
    source      : global_precipitation.tif 
    name        : global_precipitation 
    min value   :                    0 
    max value   :                11246 

``` r
#(EPSG:4326)

#c
# Top left: (40.37, 69.33)
# Bottom right: (26.93, 97.15)
him_ext <- ext(c(69.33, 97.15, 26.93, 40.37))
him_ext
```

    SpatExtent : 69.33, 97.15, 26.93, 40.37 (xmin, xmax, ymin, ymax)

``` r
#d
precip_him_ext <- crop(precip, him_ext)
precip_him_ext
```

    class       : SpatRaster 
    size        : 323, 668, 1  (nrow, ncol, nlyr)
    resolution  : 0.04166667, 0.04166667  (x, y)
    extent      : 69.33333, 97.16667, 26.91667, 40.375  (xmin, xmax, ymin, ymax)
    coord. ref. : lon/lat WGS 84 (EPSG:4326) 
    source(s)   : memory
    varname     : global_precipitation 
    name        : global_precipitation 
    min value   :                   11 
    max value   :                 4853 

``` r
#resulting dimensions: 323, 668, 1
dim(precip_him_ext)
```

    [1] 323 668   1

### 2. Printing Maps (20 points)

Still working with the precipitation data, this exercise focuses on
visualizing the data.

1.  Plot the precipitation data for the Himalayan region.

2.  Add a descriptive title to the plot.

3.  Change the palette to that of `topo.colors` (use `?topo.colors` for
    details) and print the resultant plot.

4.  Change the palette to one from
    [ColorBrewer](https://colorbrewer2.org) for sequential (continuous)
    data.

``` r
#a 
plot(precip_him_ext)
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
#b
plot(precip_him_ext, main = "Precipitation in The Himalayn Extent")
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-2-2.png)

``` r
#c
plot(precip_him_ext, 
     main = "Precipitation in The Himalayn Extent",
     col = topo.colors(35))
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-2-3.png)

``` r
#d
precip_cols <- hcl.colors(n = 50, palette = "BuPu",rev = TRUE)
plot(precip_him_ext, 
     main = "Precipitation in The Himalayn Extent",
     col = precip_cols)
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-2-4.png)

### 3. Working with Vector Data in `terra` (20 points)

1.  Create a data frame of three peaks in the Himalayan region: (`lat`,
    `lon`)

- K2: (35.93, 76.50)
- Annapurna: (28.53, 83.81)
- Mount Everest: (28.05, 86.91)

2.  Create a `SpatVector` object from the data frame with peak data.

3.  Plot the precipitation data, and add the points of the peaks onto
    the plot. Remember that we need to run the lines of code together to
    avoid an error.

4.  Add labels to the points representing the peaks to the plot.

``` r
#a
him_peaks <- data.frame(peak = c("K2", "Annapurna", "Mount Everest"),
                       lat = c(35.93, 28.53, 28.05),
                       long = c(76.50, 83.81, 86.91))
him_peaks
```

               peak   lat  long
    1            K2 35.93 76.50
    2     Annapurna 28.53 83.81
    3 Mount Everest 28.05 86.91

``` r
#b
him_peaks_vector <- vect(him_peaks, crs = crs(precip_him_ext))
him_peaks_vector
```

     class       : SpatVector 
     geometry    : points 
     dimensions  : 3, 1  (geometries, attributes)
     extent      : 76.5, 86.91, 28.05, 35.93  (xmin, xmax, ymin, ymax)
     coord. ref. : lon/lat WGS 84 (EPSG:4326) 
     names       :          peak
     type        :         <chr>
     values      :            K2
                       Annapurna
                   Mount Everest

``` r
#c
plot(precip_him_ext, 
     main = "Precipitation in The Himalayn Extent",
     col = precip_cols)
plot(him_peaks_vector, add = TRUE)
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
#d
plot(precip_him_ext, 
     main = "Precipitation in The Himalayn Extent",
     col = precip_cols)
plot(him_peaks_vector, add = TRUE)
text(him_peaks_vector, labels = "peak", pos = 4)
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-3-2.png)

### 4. Modifying Raster Values (20 points)

1.  Load in the elevation data (`global_elevation.tif`). What are the
    units for these data?

2.  Convert the units of the raster to feet.

3.  Crop the elevation data to the same geographic extent as
    precipitation data.

4.  Plot the Himalayan elevation data.

``` r
#a
elev <- rast("../data_raw/data_raw/image_files/global_elevation.tif")
elev
```

    class       : SpatRaster 
    size        : 4320, 8640, 1  (nrow, ncol, nlyr)
    resolution  : 0.04166667, 0.04166667  (x, y)
    extent      : -180, 180, -90, 90  (xmin, xmax, ymin, ymax)
    coord. ref. : lon/lat WGS 84 (EPSG:4326) 
    source      : global_elevation.tif 
    name        : global_elevation 
    min value   :             -415 
    max value   :             7412 

``` r
# units: I am going to meters based on max value

#b
elev_ft <- elev * 3.28084
# I am not positive that this will be the case for raster data as well?

#c
elev_him_ext <- crop(elev, him_ext)
elev_him_ext
```

    class       : SpatRaster 
    size        : 323, 668, 1  (nrow, ncol, nlyr)
    resolution  : 0.04166667, 0.04166667  (x, y)
    extent      : 69.33333, 97.16667, 26.91667, 40.375  (xmin, xmax, ymin, ymax)
    coord. ref. : lon/lat WGS 84 (EPSG:4326) 
    source(s)   : memory
    varname     : global_elevation 
    name        : global_elevation 
    min value   :               58 
    max value   :             7412 

``` r
#d
plot(elev_him_ext, 
     main = "Elevation in The Himalayn Extent",
     col = precip_cols)
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
#in feet for fun:
elev_him_ext_ft <- crop(elev_ft, him_ext)

plot(elev_him_ext_ft, 
     main = "Elevation in The Himalayn Extent (ft)",
     col = precip_cols)
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-4-2.png)

``` r
# yay looks like b actually worked
```

### 5. Converting Raster Objects to Spatial Vector Objects (20 points)

Create a plot that shows precipitation for the Himalayan region above
13,000 feet elevation. Use a color palette from `ColorBrewer` *and* add
a layer that is partially (50%) transparent to shade out regions below
13,000 feet. Take a look at the arguments for the `polys` function for
how to set the color and transparency.

1.  Create an object called `alpine_min` with the elevation threshold.

2.  Create a logical (TRUE/FALSE) raster object with high elevation
    values as TRUEs

3.  Convert all TRUE values (high elevation values) to NA values. We
    want the polygon to shade out areas of low elevation, so we want to
    keep those data points.

4.  Convert the logical raster from (c) to a polygon.

5.  Plot the precipitation map with a partially transparent polygon on
    top shading out the low-elevation sites.

6.  Save your final plot to the correct sub-directory in your RStudio
    Project.

``` r
#a
alpine_min <- 13000

#b
elev_high <- elev_him_ext_ft > alpine_min

#c
elev_high[elev_high] <- NA

#d
low_polygon <- as.polygons(elev_high)

#e
plot(precip_him_ext, col = precip_cols,
     main = "Himalayan Precipitation Above 13000ft")
polys(x = low_polygon, col = "brown", border = NA, alpha = 0.5) 
```

![](Week14_Assignment---Copy_files/figure-commonmark/unnamed-chunk-5-1.png)

``` r
#f
png(filename = "../data_raw/data_raw/image_files/himalaya_precip_above_13000ft.png")
plot(precip_him_ext, col = precip_cols,
     main = "Himalayan Precipitation Above 13000ft")
polys(x = low_polygon, col = "brown", border = NA, alpha = 0.5) 
dev.off()
```

    png 
      2 

### 6. OPTIONAL: Making maps with `ggplot` and `tidyterra`

In this exercise, you will recreate your map from Question 5 using
`ggplot2` and `tidyterra`.

1.  Load the two necessary packages.

2.  Using `ggplot()` and `geom_spatraster()`, plot the Himalayan
    precipitation data. Use a ColorBrewer palette for sequential data
    (hint: look at `?scale_fill_distiller`) and add a descriptive title
    with `labs()`.

3.  Using `geom_spatvector()`, add the low-elevation polygon from
    Question 5 to your plot. Shade out the regions below 13,000 feet
    with a black, 50% transparent fill and no border.

4.  Add the peaks from Question 3 to your plot as points, and label each
    point with the name of the peak (hint: look at
    `?geom_spatvector_text`).

5.  Use `ggsave()` to save this version of you plot to the appropriate
    sub-directory. Be sure to give it a different name than the plot
    from Question 5.

## Turning in Your Assignment

As a reminder, the way that you will be turning in assignments has
changed. Instead of turning in a PDF of your assignment, you will now be
giving me a link to your GitHub repository.

Before you submit, make sure you’ve done the following:

1.  Saved all of your code and changes and rendered to `gfm`.
2.  Committed all of your changes and files.
3.  Pushed your commit up to GitHub.
