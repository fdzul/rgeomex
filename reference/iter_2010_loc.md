# Iter 2010

Localities of the Census of Population and Housing 2010 of INEGI (ITER
2010): keys, names, coordinates, altitude and total population. It has
the same columns as
[iter_2020_loc](https://fdzul.github.io/rgeomex/reference/iter_2020_loc.md),
so both censuses can be joined by `entidad`, `mun` and `loc`.

## Usage

``` r
iter_2010_loc
```

## Format

A data frame with 192,247 rows (localities) and 10 variables:

- entidad:

  key of the state (2 digits).

- nom_ent:

  name of the state.

- mun:

  key of the municipality (3 digits).

- nom_mun:

  name of the municipality.

- nom_loc:

  name of the locality.

- loc:

  key of the locality (4 digits); `paste0(entidad, mun, loc)` is the
  9-digit CVEGEO.

- longitud, latitud:

  coordinates of the locality, decimal degrees (WGS84), converted from
  the degrees, minutes and seconds of ITER.

- altitud:

  altitude (metres).

- pobtot:

  total population (the sum is 112,336,538, the population of Mexico in
  2010).

## Source

<https://www.inegi.org.mx/programas/ccpv/2010/#datos_abiertos>

## Details

The rows of totals (`loc` 0000, 9998 and 9999) are not included.

## Note

Downloaded from the GeoParquet release of rgeomex-py the first time it
is used; see
[`rgeomex_load()`](https://fdzul.github.io/rgeomex/reference/rgeomex_load.md).

## Examples

``` r
# \donttest{
iter_mor <- rgeomex_load("iter_2010_loc", cve_edo = "17")
#> Downloading iter_2010_loc.parquet (first use only)
# }
```
