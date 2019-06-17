- [`RapidExtrudeSpeed`](#RapidExtrudeSpeed)
- [`CarefulExtrudeSpeed`](#CarefulExtrudeSpeed)
- [`OuterPerimeterSpeedX`](#OuterPerimeterSpeedX)
- [`MinLayerTime`](#MinLayerTime)
- [`MinExtrudeSpeed`](#MinExtrudeSpeed)

## `RapidExtrudeSpeed`
| Default Value | Type | Units
| - | - | -
| 3000 | Double | mm/s

Controls the default speed of extrusion toolpaths. Extrusion types that have speeds specified as a multiplier (e.g. `OuterPerimeterSpeedX`) will be multiplied by this value

### Example
In the examples below, toolpaths are colored by speed. Blue toolpaths are slower and red toolpaths are faster.

| `RapidExtrudeSpeed: 3000` |  `RapidExtrudeSpeed: 9000` | 
| :---: |  :---: | 
| ![RapidExtrudeSpeed-3000](images/RapidExtrudeSpeed-3000-400px.png) | ![RapidExtrudeSpeed-9000](images/RapidExtrudeSpeed-9000-400px.png) |

## `CarefulExtrudeSpeed`
| Default Value | Type | Units
| - | - | -
| 1200 | Double | mm/s

Controls the default speed of extrusion toolpaths on the first layer. Extrusion types that have speeds specified as a multiplier (e.g. `OuterPerimeterSpeedX`) will be multiplied by this value instead of `RapidExtrudeSeed` for the first layer of the print.

### Example
In the examples below, toolpaths are colored by speed. Blue toolpaths are slower and red toolpaths are faster.

| `CarefulExtrudeSpeed: 1200` |  `CarefulExtrudeSpeed: 9000` | 
| :---: |  :---: | 
| ![CarefulExtrudeSpeed-1200](images/CarefulExtrudeSpeed-1200-400px.png) | ![CarefulExtrudeSpeed-9000](images/CarefulExtrudeSpeed-9000-400px.png) |

## `OuterPerimeterSpeedX`
| Default Value | Type | Units
| - | - | -
| 0.5 | Double | N/A

Controls the speed of outer shells. Specified as a factor of `RapidExtrudeSpeed` or `CarefulExtrudeSpeed` depending on the layer. A value of 1 makes the shells the default speed. Using a lower factor than 1 slows the exterior shells down, which may help improve surface quality on the outside of the part.

### Example
In the examples below, toolpaths are colored by speed. Blue toolpaths are slower and red toolpaths are faster.

| `OuterPerimeterSpeedX: 0.5` |  `OuterPerimeterSpeedX: 1` | 
| :---: |  :---: | 
| ![OuterPerimeterSpeedX-0.5](images/OuterPerimeterSpeedX-0.5-400px.png) | ![OuterPerimeterSpeedX-1](images/OuterPerimeterSpeedX-1-400px.png) |


## `MinLayerTime`
| Default Value | Type | Units
| - | - | -
| 5 | Double | Seconds

The minimum amount of time to spend on each layer. If a layer doesn't take long enough, it will be slowed down. This can keep from depositing heat into a small area of the part too quickly, which can cause over-melting or other flaws on parts with sharp points. 

### Example
In the examples below, toolpaths are colored by speed. Blue toolpaths are slower and red toolpaths are faster.

| `MinLayerTime: 5` |  `MinLayerTime: 2.5` | 
| :---: |  :---: | 
| ![MinLayerTime-5](images/MinLayerTime-5-400px.png) | ![MinLayerTime-2.5](images/MinLayerTime-2.5-400px.png) |


## `MinExtrudeSpeed`
| Default Value | Type | Units
| - | - | -
| 400 | Double | mm/s

Controls the minimum speed to use for extrusion moves. If a bead is deposited too slowly, the material flow can become inconsistent. This ensures that features that modify the speed (e.g. `MinLayerTime`) will not reduce the extrusion speed below this safe value.

### Example
In the examples below, toolpaths are colored by speed. Blue toolpaths are slower and red toolpaths are faster.


| `MinExtrudeSpeed: 400` |  `MinExtrudeSpeed: 200` | 
| :---: |  :---: | 
| ![MinExtrudeSpeed-400](images/MinExtrudeSpeed-400-400px.png) | ![MinExtrudeSpeed-2000](images/MinExtrudeSpeed-2000-400px.png) |