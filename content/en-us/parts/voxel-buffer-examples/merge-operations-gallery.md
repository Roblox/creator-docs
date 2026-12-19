---
title: Voxel buffer example - Merge operations gallery
description: Build a gallery of terrain exhibits that shows what each voxel buffer merge operation does, with cutaways that reveal the materials inside.
---

<Alert severity="warning">
Voxel buffers are part of the **Terrain** [Early Access Program](../../early-access-programs.md) and work only in places upgraded to smooth voxels. See [Voxel buffers](../terrain-voxel-buffers.md#requirements) for requirements.
</Alert>

This example builds a gallery of terrain exhibits, one for each [merge operation](../terrain-voxel-buffers.md#merge-operations). Each exhibit is a box of terrain with a ball drawn onto the center of its top face using one operation, so you can compare the operations side by side in Studio.

<figure>
<img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Overview.jpg" width="800" alt="The finished merge operations gallery: a grid of leafy grass boxes and cracked lava balls combined in different ways, with a row of water exhibits behind them." />
<figcaption>The finished gallery, with the solid exhibits in front and the water exhibits behind them.</figcaption>
</figure>

It shows how to:

- Describe shapes with distance functions and turn them into voxel buffers.
- Build solid and liquid buffers from the same shape.
- Combine several draws into one result, and use a draw to cut terrain open.

## How it works

### What the exhibits illustrate

Each exhibit merges a ball of cracked lava into a box of leafy grass with one merge operation. The ball is centered on the top face of the box, so half of it overlaps the box and half sits in the air above it. Each result shows which parts of the two shapes the operation keeps, removes, or adds, and the two materials show which shape each surface comes from.

Many operations also change the materials inside the terrain, where you can't see them from outside. Each exhibit is cut in half along a diagonal, so the cut face shows the materials within the volume. An intact copy below each exhibit shows the outside of the same result.

### Shapes from distance functions

The `createSdf()` function fills a buffer with one signed distance per voxel. It calls a **distance function** for each voxel, passing the offset of the voxel's center from the center of the buffer. The function returns a value that's positive inside the shape and negative outside it. See [Shape: signed distance](../terrain-voxel-buffers.md#shape-signed-distance) for more about these values.

The example uses two distance functions:

- `ballDistance()` returns the ball's radius minus the distance from the center.
- `boxDistance()` uses the standard formula for the distance to the surface of a box, negated so that it's positive inside the box.

To make a new shape, write a new distance function and pass it to `createSdf()`.

### Solid and liquid buffers

`createSolidBuffer()` writes a shape to the solid channels. It gives each voxel the index of a material slot, which the script assigns with `Class.Terrain:SetMaterialSlot()`, but only where the voxel is inside the shape or close to its surface. Voxels farther outside get slot `0`, which is air.

`createLiquidBuffer()` writes the same kind of shape to the liquid channel instead, which makes water. Water uses the default water material, so it doesn't need a material channel.

`VoxelBuffer:WriteVoxels()` copies its data, so the solid and liquid buffers of each shape share one distance buffer.

### The exhibits

The `showSolidMerge()` function builds one exhibit:

1. It draws the box with the `Source` operation, which replaces whatever was there before, so every box starts the same.
2. It draws the ball, centered on the top face of the box, with the operation being shown.
3. It builds an identical copy below, which stays intact.
4. It slices the upper copy diagonally to show the materials inside. It draws the box buffer again with the `Dig` operation, scaled up 2.2 times and turned 45 degrees, and moves it toward one corner so that its inner corner reaches the exhibit's center. `Dig` removes terrain without changing the material of what's left, so the cut faces show the materials of each part of the exhibit.

The ball's buffer has a wide margin of air around the ball, wide enough that the buffer covers the whole box. That matters for operations such as `Source`, `Intersect`, and `Cut`, which also change terrain in the parts of the buffer outside the ball.

`showLiquidMerge()` builds the liquid exhibits the same way, with a water box and a water ball, without the cutaway.

All the exhibits are drawn in the order they're called, so each draw sees the result of the draws before it.

## Run the example

1. Open a copy of a place that's [upgraded to smooth voxels](../terrain-voxel-buffers.md#requirements).
2. In the [Explorer](../../studio/explorer.md), hover over **ServerScriptService**, click **&CirclePlus;**, and insert a **Script**.
3. Paste the following code into the script.
4. Start a playtest. The gallery appears around the origin. Changes made during a playtest are discarded when you stop it.

```lua title="Merge operations gallery"
--!strict

-- Builds a gallery that shows what each merge operation does. Each exhibit
-- rests a box on the terrain and draws a ball onto its top with one operation.
-- The solid operations form a 3×3 grid, with a row of liquid operations beside it.

local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain

local RESOLUTION = 4 -- Full detail; each voxel is 4×4×4 studs
local BALL_RADIUS = 5 -- In voxels
local BOX_SIZE = Vector3.new(BALL_RADIUS * 3, BALL_RADIUS * 2 - 1, BALL_RADIUS * 3) -- In voxels
local BUFFER_MARGIN = 16 -- Voxels of air around each shape inside its buffer
local SPACING = BOX_SIZE.X * 2 * RESOLUTION -- Studs between exhibits

-- Voxels farther outside a surface than this, in voxels, get no material
local AIR_THRESHOLD = -math.sqrt(3) / 2

-- Slots 23 to 63 are free for custom materials. This sample assumes slots 26 and 27 are unused.
local BOX_SLOT = 26
local BALL_SLOT = 27
terrain:SetMaterialSlot(BOX_SLOT, Enum.Material.LeafyGrass, "", terrain:GetMaterialColor(Enum.Material.LeafyGrass))
terrain:SetMaterialSlot(BALL_SLOT, Enum.Material.CrackedLava, "", terrain:GetMaterialColor(Enum.Material.CrackedLava))

-- Returns a buffer of signed distances, one 32-bit float per voxel. `distanceAt`
-- receives the offset of a voxel center from the buffer center, in voxels, and
-- returns a distance that's positive inside the shape and negative outside it.
local function createSdf(bufferSize: Vector3, distanceAt: (Vector3) -> number): buffer
	local center = bufferSize / 2
	local sdf = buffer.create(bufferSize.X * bufferSize.Y * bufferSize.Z * 4)

	-- Voxels are stored X first, then Y, then Z
	local index = 0
	for z = 0, bufferSize.Z - 1 do
		for y = 0, bufferSize.Y - 1 do
			for x = 0, bufferSize.X - 1 do
				-- Measure from the voxel center, half a voxel in from its corner
				local offset = Vector3.new(x + 0.5, y + 0.5, z + 0.5) - center
				buffer.writef32(sdf, index * 4, distanceAt(offset))
				index += 1
			end
		end
	end
	return sdf
end

local function ballDistance(offset: Vector3): number
	return BALL_RADIUS - offset.Magnitude
end

-- The standard box distance function, negated so it's positive inside the box
local function boxDistance(offset: Vector3): number
	local q = offset:Abs() - BOX_SIZE / 2
	local outside = q:Max(Vector3.zero).Magnitude
	local inside = math.min(math.max(q.X, q.Y, q.Z), 0)
	return -(outside + inside)
end

-- Returns a buffer of solid terrain with the given shape and material slot
local function createSolidBuffer(bufferSize: Vector3, sdf: buffer, slot: number): VoxelBuffer
	local voxelCount = bufferSize.X * bufferSize.Y * bufferSize.Z

	-- New buffers are filled with zeros, which is the Air slot
	local materials = buffer.create(voxelCount)
	for index = 0, voxelCount - 1 do
		if buffer.readf32(sdf, index * 4) >= AIR_THRESHOLD then
			buffer.writeu8(materials, index, slot)
		end
	end

	local voxels = terrain:CreateVoxelBuffer_beta()
	voxels:Clear(bufferSize)
	voxels:WriteVoxels({
		SolidSdf = sdf,
		SolidMaterialIndex = materials,
	})
	return voxels
end

-- Returns a buffer of water with the given shape
local function createLiquidBuffer(bufferSize: Vector3, sdf: buffer): VoxelBuffer
	local voxels = terrain:CreateVoxelBuffer_beta()
	voxels:Clear(bufferSize)
	voxels:WriteVoxels({ LiquidSdf = sdf })
	return voxels
end

local ballBufferSize = Vector3.one * (BALL_RADIUS * 2 + BUFFER_MARGIN)
local boxBufferSize = BOX_SIZE + Vector3.one * BUFFER_MARGIN

-- WriteVoxels copies its data, so the solid and liquid buffers can share each shape
local ballSdf = createSdf(ballBufferSize, ballDistance)
local boxSdf = createSdf(boxBufferSize, boxDistance)

local ball = createSolidBuffer(ballBufferSize, ballSdf, BALL_SLOT)
local box = createSolidBuffer(boxBufferSize, boxSdf, BOX_SLOT)
local liquidBall = createLiquidBuffer(ballBufferSize, ballSdf)
local liquidBox = createLiquidBuffer(boxBufferSize, boxSdf)

-- Offset from a point to the center of a box whose top face is level with it
local BOX_BELOW = Vector3.new(0, -BOX_SIZE.Y * RESOLUTION / 2, 0)
-- How far below each cutaway exhibit its intact copy sits
local INTACT_COPY = Vector3.new(0, -SPACING * 0.8, 0)
-- How much larger than an exhibit the box that cuts it open is
local CUTAWAY_SCALE = 2.2

local function showSolidMerge(position: Vector3, operation: Enum.TerrainSolidMergeOperation)
	-- Source replaces whatever an earlier exhibit left, so every box starts the same
	local boxConfig = { SolidOp = Enum.TerrainSolidMergeOperation.Source }
	local ballConfig = { SolidOp = operation }

	-- A box with the ball merged onto the center of its top
	terrain:DrawBuffer(CFrame.new(position + BOX_BELOW), 1, RESOLUTION, box, boxConfig)
	terrain:DrawBuffer(CFrame.new(position), 1, RESOLUTION, ball, ballConfig)

	-- An intact copy below, to compare with the cutaway
	terrain:DrawBuffer(CFrame.new(position + INTACT_COPY + BOX_BELOW), 1, RESOLUTION, box, boxConfig)
	terrain:DrawBuffer(CFrame.new(position + INTACT_COPY), 1, RESOLUTION, ball, ballConfig)

	-- Dig away half of the top exhibit, along a diagonal, to show the materials inside it.
	-- A large box turned 45 degrees and moved toward one corner has a face that
	-- reaches just past the exhibit's center.
	local cutterOffset = Vector3.new(0.35, -0.05, 0.35) * BOX_SIZE.X * RESOLUTION * CUTAWAY_SCALE
	local cutter = CFrame.new(position + cutterOffset) * CFrame.fromAxisAngle(Vector3.yAxis, math.rad(45))
	terrain:DrawBuffer(cutter, CUTAWAY_SCALE, RESOLUTION, box, {
		SolidOp = Enum.TerrainSolidMergeOperation.Dig,
	})
end

local function showLiquidMerge(position: Vector3, operation: Enum.TerrainLiquidMergeOperation)
	terrain:DrawBuffer(CFrame.new(position + BOX_BELOW), 1, RESOLUTION, liquidBox, {
		LiquidOp = Enum.TerrainLiquidMergeOperation.Source,
	})
	terrain:DrawBuffer(CFrame.new(position), 1, RESOLUTION, liquidBall, {
		LiquidOp = operation,
	})
end

-- One row of exhibits per X position, from -SPACING to SPACING
local SOLID_OPERATIONS: { { Enum.TerrainSolidMergeOperation } } = {
	{ Enum.TerrainSolidMergeOperation.None, Enum.TerrainSolidMergeOperation.Source, Enum.TerrainSolidMergeOperation.Paint },
	{ Enum.TerrainSolidMergeOperation.Union, Enum.TerrainSolidMergeOperation.Difference, Enum.TerrainSolidMergeOperation.Dig },
	{ Enum.TerrainSolidMergeOperation.Place, Enum.TerrainSolidMergeOperation.Intersect, Enum.TerrainSolidMergeOperation.Cut },
}

for row, operations in SOLID_OPERATIONS do
	for column, operation in operations do
		showSolidMerge(Vector3.new(row - 2, 0, column - 2) * SPACING, operation)
	end
end

-- A row of liquid exhibits beside the grid, at X = -2 * SPACING
local LIQUID_OPERATIONS: { Enum.TerrainLiquidMergeOperation } = {
	Enum.TerrainLiquidMergeOperation.None,
	Enum.TerrainLiquidMergeOperation.Source,
	Enum.TerrainLiquidMergeOperation.Union,
	Enum.TerrainLiquidMergeOperation.Difference,
	Enum.TerrainLiquidMergeOperation.Intersect,
}

for column, operation in LIQUID_OPERATIONS do
	showLiquidMerge(Vector3.new(-2, 0, column - 3) * SPACING, operation)
end
```

## Read the gallery

The boxes are leafy grass and the balls are cracked lava. The solid exhibits form a 3&times;3 grid, with the row of liquid exhibits behind it. Each solid exhibit has a cutaway with half of it dug out along a diagonal, and an intact copy below and in front of it.

### Solid operations

| Operation      | What to look for                                                                                                      |
| -------------- | --------------------------------------------------------------------------------------------------------------------- |
| **None**       | The box alone. The ball isn't drawn.                                                                                  |
| **Source**     | The ball alone. `Source` replaces everything inside the ball's buffer, including the box.                             |
| **Paint**      | The box with its shape unchanged. Where the ball overlaps the box, the material is cracked lava.                      |
| **Union**      | The box with the top half of the ball on it. Only the new surface is cracked lava.                                    |
| **Difference** | A bowl in the top of the box, lined with cracked lava.                                                                |
| **Dig**        | A bowl in the top of the box, with leafy grass walls.                                                                 |
| **Place**      | The box with the ball on it. The whole ball is cracked lava, including the half inside the box.                       |
| **Intersect**  | Only the part of the box inside the ball: a half ball, with a flat leafy grass top and a curved cracked lava surface. |
| **Cut**        | The same half ball, all leafy grass.                                                                                  |

The following close-ups show each solid exhibit, with the cutaway at the top and the intact copy at the bottom.

<GridContainer numColumns="3">
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-None.jpg" alt="The None exhibit: a leafy grass box with no ball." />
    <figcaption>None</figcaption>
  </figure>
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Source.jpg" alt="The Source exhibit: a cracked lava ball with no box." />
    <figcaption>Source</figcaption>
  </figure>
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Paint.jpg" alt="The Paint exhibit: a box with an unchanged shape, with cracked lava where the ball overlaps it, inside and on its top face." />
    <figcaption>Paint</figcaption>
  </figure>
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Union.jpg" alt="The Union exhibit: a leafy grass box with a cracked lava dome on top." />
    <figcaption>Union</figcaption>
  </figure>
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Difference.jpg" alt="The Difference exhibit: a box with a bowl in its top, lined with cracked lava." />
    <figcaption>Difference</figcaption>
  </figure>
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Dig.jpg" alt="The Dig exhibit: a box with a bowl in its top, with leafy grass walls." />
    <figcaption>Dig</figcaption>
  </figure>
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Place.jpg" alt="The Place exhibit: a box with a cracked lava ball on top, with the lava continuing inside the box." />
    <figcaption>Place</figcaption>
  </figure>
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Intersect.jpg" alt="The Intersect exhibit: a half ball with a flat leafy grass top and a curved cracked lava underside." />
    <figcaption>Intersect</figcaption>
  </figure>
  <figure>
    <img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Cut.jpg" alt="The Cut exhibit: a half ball made entirely of leafy grass." />
    <figcaption>Cut</figcaption>
  </figure>
</GridContainer>

### Liquid operations

<img src="../../assets/modeling/terrain/voxel-buffers/Merge-Gallery-Liquid-Labeled.jpg" width="800" alt="A close-up of the five liquid exhibits, each labeled with its merge operation: Intersect, Difference, Union, Source, and None." />

| Operation      | What to look for                                      |
| -------------- | ----------------------------------------------------- |
| **None**       | The box of water alone.                               |
| **Source**     | The ball of water alone.                              |
| **Union**      | The box of water with the top half of the ball on it. |
| **Difference** | A bowl in the top of the box of water.                |
| **Intersect**  | A half ball of water.                                 |

To find an exhibit in Studio, note that the exhibits are 120 studs apart around the origin, and the intact copies are 96 studs below the cutaways.

## Try changes

- **Swap the materials.** Change the materials assigned to `BOX_SLOT` and `BALL_SLOT`. Contrasting materials make each operation easiest to see.
- **Add a shape.** Write a new distance function, such as a cylinder, and draw it in place of the ball.
- **Draw at another resolution.** Change `RESOLUTION` to `8` to draw every exhibit at twice the size, with half the detail.
