- [`SparseLinearInfillStepX`](#SparseLinearInfillStepX)

## `SparseLinearInfillStepX`
| Default Value | Type | Units
| - | - | -
| 5 | Double | n/a

Controls the density of infill patterns. Specified as a multiplier of `Machine.NozzleDiamMM`. Since the setting specifies the space between fill paths, higher values create sparser fill and lower values create denser fill. For regular parallel lines fill, a value of 1 would be equivalent to a solid layer, since there would be no spacing between fill paths.

### Example

| `SparseLinearInfillStepX: 5.0` |  `SparseLinearInfillStepX: 10.0` | 
| :---: |  :---: | 
| ![SparseLinearInfillStepX-5](images/SparseLinearInfillStepX-5-400px.png) | ![SparseLinearInfillStepX-10](images/SparseLinearInfillStepX-10-400px.png) |
