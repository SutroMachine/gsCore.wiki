- [`SolidFillNozzleDiamStepX`](#SolidFillNozzleDiamStepX)

## `SolidFillNozzleDiamStepX`
| Default Value | Type | Units
| - | - | -
| 1 | Double | n/a

Controls the density of solid infill. Specified as a multiplier of `Machine.NozzleDiamMM`. Since the setting specifies the space between fill paths, higher values create sparser fill and lower values create denser fill. For regular parallel lines fill, a value of 1 would be equivalent to a solid layer, since there would be no spacing between fill paths. Since some overlap between the fill paths may be desired, this should be somewhere between 1.0 and 0.8 for optimal results.

### Example

| `SolidFillNozzleDiamStepX: 1` |  `SolidFillNozzleDiamStepX: 2` | 
| :---: |  :---: | 
| ![SolidFillNozzleDiamStepX-1](images/SolidFillNozzleDiamStepX-1-400px.png) | ![SparseLinearInfillStepX-2](images/SolidFillNozzleDiamStepX-2-400px.png) |
