# ICA Probabilistic Cortical Parcellation

Brain atlas for the probabilistic independent component analysis (ICA)
cortical parcellation with 163 regions. Contains 2D polygon geometry for
[`ggseg::geom_brain()`](https://ggsegverse.github.io/ggseg/reference/ggbrain.html).

## Usage

``` r
ica()
```

## Value

A
[ggseg.formats::ggseg_atlas](https://ggsegverse.github.io/ggseg.formats/reference/ggseg_atlas.html)
object (cortical).

## References

Beckmann CF, Smith SM (2004). Probabilistic Independent Component
Analysis for Functional Magnetic Resonance Imaging. *IEEE Transactions
on Medical Imaging*, 23(2):137-152.
[doi:10.1109/TMI.2003.822821](https://doi.org/10.1109/TMI.2003.822821)

## Examples

``` r
ica()
#> 
#> ── ica ggseg atlas ─────────────────────────────────────────────────────────────
#> Type: cortical
#> Regions: 168
#> Hemispheres: left, right
#> Views: inferior, medial, lateral, superior
#> Palette: ✔
#> Rendering: ✔ ggseg
#> ✔ ggseg3d (vertices)
#> ────────────────────────────────────────────────────────────────────────────────
#>    hemi       region           label      display
#> 1  left  lh region 1  lh_LH_region_1  LH_region_1
#> 2  left  lh region 2  lh_LH_region_2  LH_region_2
#> 3  left  lh region 3  lh_LH_region_3  LH_region_3
#> 4  left  lh region 4  lh_LH_region_4  LH_region_4
#> 5  left  lh region 5  lh_LH_region_5  LH_region_5
#> 6  left  lh region 6  lh_LH_region_6  LH_region_6
#> 7  left  lh region 7  lh_LH_region_7  LH_region_7
#> 8  left  lh region 8  lh_LH_region_8  LH_region_8
#> 9  left  lh region 9  lh_LH_region_9  LH_region_9
#> 10 left lh region 10 lh_LH_region_10 LH_region_10
#> ... with 158 more rows
plot(ica())
```
