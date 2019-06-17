- [`EnableBridging`](#EnableBridging)
- [`BridgeFillNozzleDiamStepX`](#BridgeFillNozzleDiamStepX)


## `EnableBridging`
| Default Value | Type | Units
| - | - | -
| true | Bool | n/a

If true, bridges will be created where possible. A bridge is where two or more regions of the part that were separate on the previous layer are joined on the current layer. Bridges have special settings, with slower speeds and different fill alignment to reduce sag.

Note that if printing with support, bridging can eliminate the need for support in some areas. 

### Example

| `EnableBridging: false` |  `EnableBridging: true` | 
| :---: |  :---: | 
| ![EnableBridging-false](images/EnableBridging-false-400px.png) | ![EnableBridging-true](images/EnableBridging-true-400px.png) |


## `BridgeFillNozzleDiamStepX`
| Default Value | Type | Units
| - | - | -
| 0.85 | Double | n/a

Controls the density of bridge patterns. Specified as a multiplier of `Machine.NozzleDiamMM`. Since the setting specifies the space between fill paths, higher values create sparser fill and lower values create denser fill. Since bridges should be solid, this value should be close to 1, but tighter spacing may be necessary to compensate for the rounder bead shape that occurs when printing over empty space instead of a previous layer. 

### Example

| `BridgeFillNozzleDiamStepX: 0.85` |  `BridgeFillNozzleDiamStepX: 1.7` | 
| :---: |  :---: | 
| ![BridgeFillNozzleDiamStepX-0.85](images/BridgeFillNozzleDiamStepX-0.85-400px.png) | ![BridgeFillNozzleDiamStepX-1.7](images/BridgeFillNozzleDiamStepX-1.7-400px.png) |
