- [`OuterShellLast`](#OuterShellLast)
- [`ShellsFillNozzleDiamStepX`](#ShellsFillNozzleDiamStepX)


## `OuterShellLast`
| Default Value | Type | Units
| - | - | -
| false | Bool | n/a

If set to true, the outer shell will be scheduled after all other toolpaths in its layer.

### Example
In the images below, the toolpaths are colored by sequence such that blue is earlier and red is later.

| `OuterShellLast: false` |  `OuterShellLast: true` | 
| :---: |  :---: | 
| ![OuterShellLast-false](images/OuterShellLast-false-400px.png) | ![OuterShellLast-true](images/OuterShellLast-true-400px.png) |

## `ShellsFillNozzleDiamStepX`
| Default Value | Type | Units
| - | - | -
| 1.0 | Double | n/a

Controls the amount of space between exterior shells centerlines. A value of 1 leaves no gap between shells, while a value of 2 would leave a wide gap. Since some overlap helps ensure the shells are bonded to each other, the value should be between 0.8 and 1.0 for optimal results.

### Example

| `ShellsFillNozzleDiamStepX: 1` |  `ShellsFillNozzleDiamStepX: 2` | 
| :---: |  :---: | 
| ![ShellsFillNozzleDiamStepX-1](images/ShellsFillNozzleDiamStepX-1-400px.png) | ![ShellsFillNozzleDiamStepX-2](images/ShellsFillNozzleDiamStepX-2-400px.png) |