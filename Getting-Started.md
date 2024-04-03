# Arena Generator

Once the plugin is installed, you can place the arena generator directly into your level to try it out. By going to Place Actors->All Classes->Base Arena Generator, you can create a generator in level. REMEMBER that if either the mesh group array is empty, section list is empty that the arena will not attempt to generate when prompted. It is up to you, the user, to fill out these arrays. Here are defined all the parameters than can be modified for generation in the details panel when interacting with a Base Arena Generator in the Editor.

## Generation Rules

These parameters determine Actor-level behavior of the arena generation. 
- Arena Placement on Actor will determine where the arena should spawn in relation to the character origin. By default this will be the center.
- Arena Seed will determine what seed to use for randomization
- Load Meshes Async will generate the arena asynchronously (not yet supported)
- Use Hierarchical Instances will attempt to add hierarchical instances instead of regular ones (not yet supported)

## Arena Functions

- `GenerateArena()` will iterate on the build rules of sections in the section list and mesh groups under the Arena Parameters. 
- `WipeArena()` will delete instances created from arena parameters and reset calculated values

## Mesh Groups

- `Mesh Dimensions` determine the length, width, and height of the meshes linked within the group meshes array. These are used for shape calculations of the arena grid/polygons, and should be used in an approximate manner.
- `Mesh Scale` will determine the scale of the meshes within the arena
- `Group Meshes` hold the array of meshes that utilize the same dimensions and scale for tiling. Each Index has an object reference to which mesh should be used and an origin type, which determines where the origin of the mesh sits in relation to the span of the mesh. In all calculations, the target for tiling is to move the mesh to an XY_Positive type of origin, so that its dimensions span positively across the X and Y axes

## Section List and Sections

The section list holds all indices of sections to be used to build for that specific arena generator. Each section has three important bits of information: the Section Build Order Rules, Targets, and Build Rules.

### Section Build Order Rules

This determines what base shape should be used to determine behavior, and how parameters of that base shape should lead the generation given targets and build rules. It will target the first Build Rules with section type of the corresponding shape, and default to the first index of the build rules array if it fails to find a match for the corresponding build order rules. As grids hold a rectangular shape and polygons converge towards circles as they gain more sides, it is useful to distinguish which shape should be used in relation to parameters to lead calculations. In some cases, you may want the grid the arena sits on to fit within a space, and other cases you may want the polygon itself to fully occupy a given radius or to have very specific dimensions. In those cases, you would want to use the specific rule for the case:

- `Grid Leads by Dimensions`: the grid will use the `Target Grid Dimensions` parameter times the dimensions of the given `Mesh Group ID` in the Build Rules. This is particularly useful if you want to have an inaccurately large base for your arena and pairs nicely with Mesh Group larger scales.
- `Grid Leads by Radius`: The `Target Inscribed Radius` will be used to determine what dimensions the grid can have given the `Mesh Group ID`'s mesh dimensions. This is ideal for situations you want a grid to fit as much as it can within a radius.
- `Polygon Leads by Dimensions`: the size of the arena will be determined given the `Target Tiles Per Side`, `Target Polygon sides`, and `Mesh Group ID`'s mesh size. This is great if you want the sides of your arena to be very specific in dimensions.
- `Polygon Leads by Radius`: Given `Target Polygon Sides` and a `Target Inscribed Radius`, the generator will attempt to fit a section within the radius with as many tiles per side as it can without exceeding the bounds made by the radius.

### Targets

All four parameters end up being calculated using one or two of these depending on the Build Order Rules used. They are:
- `Target Inscribed Radius`
- `Target Polygon Sides`
- `Target Tiles Per Side`
- `Target Grid Dimensions`

### Build Rules

- `Section Type` : Grid/Polygon. Will determine whether the build rules will create a square or a regular polygon
- `Section Amount` : How many times should these build rules be repeated in a row. Think of it as the height parameter, or how many rows of this pattern has.
- `Mesh Group ID` : Which index of the Mesh Groups should be used. Defaults to 0 if larger than mesh group array or negative.
- `Updates Origin Offset Height` : Whether this subsection should add to the relative height of origin to be used for placement of the next subsection within the section indexed
- `Default Rotation` : The rotation each tile should start at in relation to the placement orientation. This is affected additively by other parameters that affect orientation
- `Rotation Rule` : Determines what additive orientation modifiers should be applied. `None` means only default rotation and relative placement rotation will be used. `RotatedByYP` means that the tiles will be randomly rotated by 360 divided by `Yaw Possibilities`, especially useful in oriented square or polygonal meshes. `RotateYawRandomly` does exactly that.
- `Yaw Possibilities` : Amount to divide 360 by, and default to 4. Will only be used if `Rotation Rule` is `RotateByYP`.
- `Warp Placement` : Whether warping within `Warp Range` would whappen. Warping offsets the placement location of tiles by their respective values. 
- `Warp Range` : Vector defining the half range of warping. Displacement would occur by both the positive and negative values provided in the relative direction of the placement forward vector (e.g. warp range of <0, 10, 0> in a hexagon would warp the cube further and closer to the center of the shape by 10 world units, but in grids would shift the placement between -10 and 10 world units along the y axis). This value is defaulted to <0, 0, 1> to combat Z-fighting from positioning meshes at the same height.
- `Warp Concavity Strength` : The value to use for concavity. Will only affect displacement when `WarpPlacement` is set to true and value is nonzero. Value is in worldly units and can be negative. 
- `Init Offset by Width Scalar` : How much should the subsection be initially offset by scalars of its `Mesh Group ID`'s `mesh dimensions` along the placement direction's right vector. For polygons this means how should it initially be pushed or pulled away from the center of the shape. Affects origin updates, default is 0.
-` Offset by Width Increment` : How much should each iteration of the subsection defined by `SectionAmount` be offset along the placement direction's right vector for each increment. This is a scalar relative to the associated mesh dimension. Affects origin updates, default is 0. Useful for making roofs, pyramids, stairs, or incremental things.
- `Init Offset by Height Scalar` : How much should the subsection be initially offset by scalars of its `Mesh Group ID`'s `mesh dimensions` along the arena generator Z-axis. Does not affect origin updates, default is 0.
- `Offset by Height Increment` : How much should each iteration of the subsection defined by `SectionAmount` be offset along the arena generator's Z-axis for each increment. This is a scalar relative to the associated mesh dimension. Affects origin updates, default is 1. Useful for making roofs, pyramids, stairs, or incremental things.


