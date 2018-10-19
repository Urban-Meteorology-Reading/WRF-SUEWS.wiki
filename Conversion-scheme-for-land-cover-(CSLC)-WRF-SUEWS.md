# Conversion scheme for land cover (CSLC) WRF-SUEWS

## background


## implementation


## usage

``` fortran
&landuse
suews_cat_ind(1,  1:10)     = 13,
suews_cat_frac(1, 1:10)     = 0.5,
suews_cat_ind(2,  1:10)     = 13,
suews_cat_frac(2, 1:10)     = 0.5,
suews_cat_ind(3,  1:10)     = 1,  2,  5,
suews_cat_frac(3, 1:10)     = 1,  1,  1,
suews_cat_ind(4,  1:10)     = 3,  4,
suews_cat_frac(4, 1:10)     = 1,  1,
suews_cat_ind(5,  1:10)     = 6,  7,  8,  9,  10,  12,  14,
suews_cat_frac(5, 1:10)     = 1,  1,  1,  1,  1,   1,   1,
suews_cat_ind(6,  1:10)     = 16, 18, 19, 20,
suews_cat_frac(6, 1:10)     = 1,  1,  1,  1,
suews_cat_ind(7,  1:10)     = 11, 17,
suews_cat_frac(7, 1:10)     = 1,  1,
suews_cat_ind(8,  1:10)     = -999, -999
suews_cat_frac(8, 1:10)     = 1,  1,
```