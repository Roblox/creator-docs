---
title: Voxel buffers
description: Use voxel buffers to copy, generate, combine, and stamp blocks of smooth terrain from scripts.
---

<Alert severity="warning">
Voxel buffers are part of the **Terrain** [Early Access Program](../early-access-programs.md) and are available only to members of the program, in places upgraded to smooth voxels. The API is a beta: names, behavior, and limits can change before general release, and methods ending in `_beta` will be renamed. Don't rely on voxel buffers in published experiences yet.
</Alert>

<Alert severity="info">
While voxel buffers are in early access, their methods don't appear in the Engine API reference. This page includes the [full reference](#api-reference) for `VoxelBuffer` and the related `Class.Terrain` methods.
</Alert>

A **voxel buffer** is a box of terrain voxels that lives outside of the world. Scripts use voxel buffers to move blocks of terrain around and combine them: read a region of terrain into a buffer, build a shape in a buffer (for example, from a heightmap), or combine several buffers, and then draw the result into the terrain or into another buffer. Each draw can move, rotate, and scale the buffer, and a **merge operation** controls how its voxels combine with what's already there.

Voxel buffers suit any task that changes a lot of terrain at once, such as:

- **Impact effects** that leave a crater and a pattern of scorched material on the terrain.
- **Mining and digging**, where players carve into the terrain to reveal the materials already inside it.
- **Stamping** mountains, valleys, caves, or overhangs onto existing terrain, including terrain generated from a heightmap.
- **Copying and pasting** terrain features, such as duplicating a hill at a new position and angle.
- **Planting deposits** of a material inside existing terrain without changing its surface, for players to uncover later.
- **Procedural generation** in Studio plugins or at runtime.

For complete scripts that put these ideas together, see [Examples](#examples).

## Requirements

To use voxel buffers:

1. Join the **Terrain** Early Access Program and update Studio, as described in [Early Access Programs](../early-access-programs.md).
2. Open a copy of your place, open the [Terrain Editor](../studio/terrain-editor.md), and click **Upgrade** in the **Smooth Voxels** prompt. Voxel buffer methods raise an error on terrain that hasn't been upgraded.

<Alert severity="warning">
You can undo the upgrade only until you close Studio. After that, the only way to get your old terrain back is to restore an earlier place version, and only the early access build can open the upgraded place. Follow the steps in [Protect your game files](../early-access-programs.md#protect-your-game-files) before you upgrade, and never upgrade a live, published place.
</Alert>

## Voxel buffer APIs

Voxel buffers introduce new APIs for `Class.Terrain` and the `VoxelBuffer` object. For their parameters and return values, see the [API reference](#api-reference) at the end of this page.

### Terrain methods

| Method                                                               | Description                                                   |
| -------------------------------------------------------------------- | ------------------------------------------------------------- |
| [`Terrain:CreateVoxelBuffer_beta()`](#terraincreatevoxelbuffer_beta) | Creates an empty voxel buffer.                                |
| [`Terrain:ReadBuffer()`](#terrainreadbuffer)                         | Copies a region of terrain into a new voxel buffer.           |
| [`Terrain:DrawBuffer()`](#terraindrawbuffer)                         | Draws a voxel buffer into the terrain.                        |
| [`Terrain:NormalizeAndDrawBuffer()`](#terrainnormalizeanddrawbuffer) | Normalizes a voxel buffer, then draws it into the terrain.    |
| [`Terrain:WaitForDrawsAsync()`](#terrainwaitfordrawsasync)           | Yields until every terrain draw called before it is complete. |
| [`Terrain:HasPendingDraws()`](#terrainhaspendingdraws)               | Returns whether any terrain draw isn't complete yet.          |

### VoxelBuffer methods

| Method                                                         | Description                                                              |
| -------------------------------------------------------------- | ------------------------------------------------------------------------ |
| [`VoxelBuffer:GetSizeInVoxels()`](#voxelbuffergetsizeinvoxels) | Returns the size of the buffer, in voxels.                               |
| [`VoxelBuffer:Clear()`](#voxelbufferclear)                     | Sets every voxel to air, and optionally resizes the buffer.              |
| [`VoxelBuffer:WriteVoxels()`](#voxelbufferwritevoxels)         | Replaces the contents of one or more channels.                           |
| [`VoxelBuffer:ReadVoxelsAsync()`](#voxelbufferreadvoxelsasync) | Yields, then returns a copy of one or more channels.                     |
| [`VoxelBuffer:DrawBuffer()`](#voxelbufferdrawbuffer)           | Draws another voxel buffer into this one.                                |
| [`VoxelBuffer:FromHeightmap()`](#voxelbufferfromheightmap)     | Fills the buffer with terrain shaped by a heightmap.                     |
| [`VoxelBuffer:Normalize()`](#voxelbuffernormalize)             | Recomputes distance values from the surface.                             |
| [`VoxelBuffer:Unclamp()`](#voxelbufferunclamp)                 | Extends clamped distance values to their full distance from the surface. |

The `mergeConfig` parameter is a dictionary with the keys `SolidOp` (a `TerrainSolidMergeOperation`), `LiquidOp` (a `TerrainLiquidMergeOperation`), and `Magnitude` (a number). See [Merge operations](#merge-operations).

## Concepts

### Voxels and resolution

Terrain is made up of **voxels**, cells in a 3D grid that each hold a shape value and a material. At full detail, each terrain voxel is 4&times;4&times;4 studs.

Inside a voxel buffer, every size and position is measured in **voxels**, not studs. A buffer doesn't know how big its voxels are in the world. Studs are used only by the three methods that connect a buffer to the terrain: `ReadBuffer()`, `DrawBuffer()`, and `NormalizeAndDrawBuffer()`. These methods take a **resolution**, the size of a voxel in studs.

| Resolution           | Voxel size              | Use                                                                                |
| -------------------- | ----------------------- | ---------------------------------------------------------------------------------- |
| `4`                  | 4&times;4&times;4 studs | Full detail. Use this for most edits.                                              |
| `8`                  | 8&times;8&times;8 studs | Half detail. A buffer covers eight times the volume for the same number of voxels. |
| `16`, `32`, &hellip; | 16 studs and up         | Coarser detail, for very large, distant, or rough features.                        |

The resolution must be a power of two and at least `4`. Coarser resolutions let a small buffer cover a large area, at the cost of detail. See [Known limitations](#known-limitations) for how coarse draws interact with detailed terrain.

### Shape: signed distance

Smooth-voxel terrain stores its shape as a **signed distance** in each voxel: how far the center of the voxel is from the nearest terrain surface, measured in voxels.

- A **positive** value means the voxel is **inside** the terrain. `2` means two voxels below the surface.
- A **negative** value means the voxel is **outside** the terrain, in air. `-2` means two voxels above the surface.
- **Zero** is exactly on the surface.

Terrain renders its surface wherever the values cross zero, smoothly interpolated between voxel centers. For example, to describe a ball with a radius of 6 voxels, set each voxel to `6 - distance`, where `distance` is the distance from the voxel center to the center of the ball.

<img src="../assets/modeling/terrain/voxel-buffers/Signed-Distance.svg" width="800" alt="A grid of voxels around a circular terrain surface, each labeled with its signed distance to the surface: positive inside the terrain, negative outside in the air, and close to 0 next to the surface." />

A voxel buffer holds two signed distance channels: one for **solid** terrain and one for **liquid** (water). The two are independent, so a voxel can be inside rock and water at once, such as submerged rock under a lake.

<Alert severity="info">
Distance values don't need to be exact everywhere. The terrain mostly uses the values near the surface, within about two voxels of it. Values far from the surface only need the right sign. If your values aren't true distances, such as after many combining operations, call `Normalize()` to correct them. See [Normalize and unclamp](#normalize-and-unclamp).
</Alert>

### Materials

Voxel buffers refer to materials by **slot index**, a number from `0` to `63`, rather than by `Enum.Material`. Slots are described in [Script custom terrain materials](../parts/custom-terrain-materials.md#script-custom-terrain-materials):

- Slot `0` is `Enum.Material.Air|Air` and slot `1` is `Enum.Material.Water|Water`.
- Slots `2` to `22` hold the default terrain materials.
- Slots `23` to `63` are free for custom materials, which you create with `Class.Terrain:SetMaterialSlot()`.

Each voxel has a **solid material** slot and a **liquid material** slot. A liquid material of `0` means the default water.

To use a material in a script, assign it to one of the free slots with `Class.Terrain:SetMaterialSlot()`. Assigning a slot replaces whatever it held before, so terrain already painted with that slot changes to the new material.

```lua title="Assign a material slot"
local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain

-- Slots 23 to 63 are free for custom materials. This assumes slot 24 is unused.
local BASALT_SLOT = 24
terrain:SetMaterialSlot(BASALT_SLOT, Enum.Material.Basalt, "", terrain:GetMaterialColor(Enum.Material.Basalt))
```

The examples in this guide always assign each material to the same slot, so you can run several of them in one place. They assume the following slots are unused:

| Slot | Material                    |
| ---- | --------------------------- |
| `23` | `Enum.Material.Grass`       |
| `24` | `Enum.Material.Basalt`      |
| `25` | `Enum.Material.Sand`        |
| `26` | `Enum.Material.LeafyGrass`  |
| `27` | `Enum.Material.CrackedLava` |

### Channels

Each kind of per-voxel data is a **channel**. `ReadVoxelsAsync()` and `WriteVoxels()` exchange channels as `Library.buffer|buffers`, with one value per voxel:

<table>
  <thead>
    <tr>
      <th>Channel</th>
      <th>Value type</th>
      <th>Bytes per voxel</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>`SolidSdf`</td>
      <td>32-bit float (`Library.buffer.readf32()`)</td>
      <td>4</td>
      <td>Signed distance to the solid surface, in voxels.</td>
    </tr>
    <tr>
      <td>`LiquidSdf`</td>
      <td>32-bit float (`Library.buffer.readf32()`)</td>
      <td>4</td>
      <td>Signed distance to the liquid surface, in voxels.</td>
    </tr>
    <tr>
      <td>`SolidMaterialIndex`</td>
      <td>8-bit unsigned integer (`Library.buffer.readu8()`)</td>
      <td>1</td>
      <td>Solid material slot index.</td>
    </tr>
    <tr>
      <td>`LiquidMaterial`</td>
      <td>8-bit unsigned integer (`Library.buffer.readu8()`)</td>
      <td>1</td>
      <td>Liquid material slot index; `0` is the default water.</td>
    </tr>
  </tbody>
</table>

Voxels are stored in order of **X first, then Y, then Z**. For a buffer of size `sizeX × sizeY × sizeZ`, the voxel at position `(x, y, z)`, counting from `0`, is at index:

```lua
local index = x + y * sizeX + z * sizeX * sizeY
```

Multiply the index by the channel's bytes per voxel to get its byte offset in the buffer, for example `index * 4` for `SolidSdf`.

<img src="../assets/modeling/terrain/voxel-buffers/Voxel-Layout.svg" width="700" alt="Two slices of a buffer 4 voxels wide, 3 high, and 2 deep, with each voxel labeled with its index: 0 to 11 in the first slice and 12 to 23 in the second." />

### Operations are queued

Voxel buffer work can be heavy, so most methods don't do the work right away. Instead, each call **queues** an operation and returns immediately, and the engine runs the queued operations in the background. Because of this, scripts don't wait on most calls, and calling methods in a tight loop doesn't freeze the experience.

The engine guarantees that the result is the same as if every operation ran immediately, in the order you called it:

- Operations on a buffer run in the order you call them. A `ReadVoxelsAsync()` call sees the result of every earlier call on that buffer.
- Terrain draws and reads run in the order you call them. `ReadBuffer()` sees exactly the draws called before it, and none called after it.
- A draw uses the contents the buffer had when you called it. You can change or clear the buffer right after calling `DrawBuffer()` without affecting the draw.

Only two methods yield:

- `VoxelBuffer:ReadVoxelsAsync()` resumes your script with the buffer's voxel data once every earlier operation on the buffer has run.
- `Terrain:WaitForDrawsAsync()` resumes your script once every terrain draw called before it is complete.

Large draws reach the terrain over several frames. Players can see a large draw appear in pieces, and other terrain methods, such as `Class.Terrain:ReadVoxels()`, can see a draw that's only partly finished. Call `Terrain:WaitForDrawsAsync()` first when you need the finished result, or use `Terrain:HasPendingDraws()` to check without waiting.

## Create and read buffers

There are two ways to get a voxel buffer:

- `Terrain:CreateVoxelBuffer_beta()` returns an empty buffer. Call `Clear()` with a size to give it voxels; every voxel starts as air.
- `Terrain:ReadBuffer()` returns a new buffer filled with a copy of a region of terrain.

A buffer can hold up to 33,554,432 voxels, such as 512&times;256&times;256.

The following example copies a hill and pastes a rotated copy of it elsewhere. The region passed to `ReadBuffer()` must line up with the voxel grid at the chosen resolution, so every coordinate is a multiple of `4`.

```lua title="Copy and paste terrain"
local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain
local RESOLUTION = 4 -- Full detail; each voxel is 4×4×4 studs

-- Read a 128×64×128 stud region, which is 32×16×32 voxels
local region = Region3.new(Vector3.new(0, 0, 0), Vector3.new(128, 64, 128))
local hill = terrain:ReadBuffer(region, RESOLUTION)

-- Draw the copy centered 300 studs away, rotated 45 degrees
local destination = CFrame.new(364, 32, 64) * CFrame.Angles(0, math.rad(45), 0)
terrain:DrawBuffer(destination, 1, RESOLUTION, hill, {
	SolidOp = Enum.TerrainSolidMergeOperation.Union,
	LiquidOp = Enum.TerrainLiquidMergeOperation.Union,
})
```

`ReadBuffer()` returns its buffer right away, at its final size, and fills it in the background. You can use the buffer immediately; later operations on it wait for the read.

## Draw into terrain

`Terrain:DrawBuffer()` draws a buffer into the terrain:

- `cframe` is the world position and orientation, in studs, of the **center** of the buffer.
- `scale` stretches the buffer evenly on all axes. At `1`, each buffer voxel covers one terrain voxel; at `2`, each covers two terrain voxels on each axis.
- `resolution` chooses the terrain detail level to draw into, and the size of a voxel in studs.
- `mergeConfig` chooses how the buffer combines with the terrain. See [Merge operations](#merge-operations).

The drawn box is `buffer size × scale × resolution` studs on each side, centered on `cframe`.

The following example carves a crater and lines it with basalt. It assigns basalt to a [material slot](#materials), writes a ball shape into a buffer, then subtracts it from the terrain with the `Difference` operation, which gives the carved surface the buffer's material.

```lua title="Carve a crater"
local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain
local RESOLUTION = 4
local RADIUS = 6 -- In voxels; 24 studs at full detail

-- Slots 23 to 63 are free for custom materials. This sample assumes slot 24 is unused.
local BASALT_SLOT = 24
terrain:SetMaterialSlot(BASALT_SLOT, Enum.Material.Basalt, "", terrain:GetMaterialColor(Enum.Material.Basalt))

-- Leave a margin of air around the ball so its surface fits inside the buffer
local size = RADIUS * 2 + 4
local voxelCount = size * size * size
local center = size / 2

local solidSdf = buffer.create(voxelCount * 4)
local materials = buffer.create(voxelCount)

local index = 0
for z = 0, size - 1 do
	for y = 0, size - 1 do
		for x = 0, size - 1 do
			-- Measure from the voxel center, half a voxel in from its corner
			local offset = Vector3.new(x + 0.5 - center, y + 0.5 - center, z + 0.5 - center)
			buffer.writef32(solidSdf, index * 4, RADIUS - offset.Magnitude)
			buffer.writeu8(materials, index, BASALT_SLOT)
			index += 1
		end
	end
end

local ball = terrain:CreateVoxelBuffer_beta()
ball:Clear(Vector3.new(size, size, size))
ball:WriteVoxels({
	SolidSdf = solidSdf,
	SolidMaterialIndex = materials,
})

local function makeCrater(position: Vector3)
	terrain:DrawBuffer(CFrame.new(position), 1, RESOLUTION, ball, {
		SolidOp = Enum.TerrainSolidMergeOperation.Difference,
	})
end

makeCrater(Vector3.new(0, 20, 0))
```

<figure>
<img src="../assets/modeling/terrain/voxel-buffers/Crater.jpg" width="800" alt="A bowl-shaped crater carved into flat grassy terrain and lined with dark basalt, with a character standing at its edge for scale." />
<figcaption>The crater, lined with basalt.</figcaption>
</figure>

Drawing a buffer doesn't change it, so you can draw the same buffer many times, at different positions and scales, without rebuilding it. To dig without changing the terrain's material, as in a mining game, use `Dig` instead.

## Generate from a heightmap

`VoxelBuffer:FromHeightmap()` fills a buffer with terrain from a grid of heights, one 32-bit float per sample, stored in a `Library.buffer` with samples in order of X first, then Z. Each height is multiplied by `scale` and added to `offset` to give a height in buffer voxels. The result is a closed shape: a top surface that follows the heights, a flat bottom at `offset`, and vertical sides at the edges of the heightmap. To blend the edges into the surrounding terrain instead, make the heights fall to zero at the edges.

Pass a solid material slot to fill the solid channels, or a water slot to fill the liquid channels. A solid and a liquid call on the same buffer combine, so you can, for example, generate a valley and then a river along its floor.

The following example generates a round hill on a square of level ground. The ground is 4 voxels thick, so its edges form low vertical sides.

```lua title="Generate a hill from a heightmap"
local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain
local RESOLUTION = 4
local PADDING = 3 -- Voxels of air between the terrain and the faces of the buffer
local GROUND_SIZE = 58 -- Heightmap samples, and voxels, along X and Z
local GROUND_HEIGHT = 4 -- Thickness of the level ground, in voxels
local HILL_RADIUS = 14 -- In voxels
local HILL_HEIGHT = 12 -- Height of the hill above the ground, in voxels
local BUFFER_SIZE = Vector3.new(GROUND_SIZE, GROUND_HEIGHT + HILL_HEIGHT, GROUND_SIZE) + Vector3.one * PADDING * 2

-- Slots 23 to 63 are free for custom materials. This sample assumes slot 23 is unused.
local GRASS_SLOT = 23
terrain:SetMaterialSlot(GRASS_SLOT, Enum.Material.Grass, "", terrain:GetMaterialColor(Enum.Material.Grass))

-- Heights in voxels: level ground everywhere, with a round hill at the center
local heights = buffer.create(GROUND_SIZE * GROUND_SIZE * 4)
for z = 0, GROUND_SIZE - 1 do
	for x = 0, GROUND_SIZE - 1 do
		local distance = Vector2.new(x - GROUND_SIZE / 2, z - GROUND_SIZE / 2).Magnitude / HILL_RADIUS
		-- A smooth bump: 1 at the center of the hill, and 0 at its edge and beyond
		local bump = (math.cos(math.pi * math.min(distance, 1)) + 1) / 2
		buffer.writef32(heights, (x + z * GROUND_SIZE) * 4, GROUND_HEIGHT + HILL_HEIGHT * bump)
	end
end

local hill = terrain:CreateVoxelBuffer_beta()
hill:Clear(BUFFER_SIZE)
-- Spread the samples across the buffer inside its padding. An offset of PADDING puts the
-- bottom of the ground above the bottom of the buffer, and a scale of 1 keeps the heights in voxels.
local area = Rect.new(PADDING, PADDING, PADDING + GROUND_SIZE, PADDING + GROUND_SIZE)
hill:FromHeightmap(heights, GROUND_SIZE, GROUND_SIZE, area, PADDING, 1, GRASS_SLOT)

-- Normalize the shape and draw it in one step, with the bottom of the ground at Y = 0
local center = CFrame.new(0, (BUFFER_SIZE.Y / 2 - PADDING) * RESOLUTION, 0)
terrain:NormalizeAndDrawBuffer(center, 1, RESOLUTION, hill, {
	SolidOp = Enum.TerrainSolidMergeOperation.Union,
})
```

<figure>
<img src="../assets/modeling/terrain/voxel-buffers/Hill.jpg" width="800" alt="A smooth, round grassy hill rising from level grassy ground, with a character standing on top for scale." />
<figcaption>The hill, on level ground.</figcaption>
</figure>

For a larger example that combines a noise heightmap with an ocean and a cave, see [Island scene](voxel-buffer-examples/island-scene.md).

## Combine buffers

`VoxelBuffer:DrawBuffer()` draws one buffer into another, with the same transform and merge options as a terrain draw. Use it to build complex shapes, such as a mountain range from several peaks, before drawing the result into the terrain once.

Unlike a terrain draw, every value is in voxels of the destination buffer: `cframe` places the center of the source buffer relative to the **center** of the destination buffer, and `scale` sizes the source in destination voxels. Parts of the source that fall outside the destination are clipped.

```lua title="Build a mountain range"
local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain
local RESOLUTION = 8 -- Half detail, for a large feature

-- A single peak, built elsewhere (for example, with FromHeightmap)
local peak: VoxelBuffer = buildPeak()

local range = terrain:CreateVoxelBuffer_beta()
range:Clear(Vector3.new(256, 64, 96))

for i = 0, 4 do
	local position = CFrame.new(-100 + i * 50, 0, 0) * CFrame.Angles(0, math.rad(i * 37), 0)
	local scale = 0.8 + 0.1 * i
	range:DrawBuffer(position, scale, peak, {
		SolidOp = Enum.TerrainSolidMergeOperation.Union,
	})
end

-- Stamp the range, applying its materials only to the new surfaces
terrain:NormalizeAndDrawBuffer(CFrame.new(0, 256, 0), 1, RESOLUTION, range, {
	SolidOp = Enum.TerrainSolidMergeOperation.Union,
})
```

A buffer can draw into itself, including into overlapping areas. A buffer can only draw into, or be drawn from, buffers created by the same `Class.Terrain`.

## Read voxel data

`VoxelBuffer:ReadVoxelsAsync()` yields until every earlier operation on the buffer has run, then returns a dictionary with one `Library.buffer` per requested channel.

```lua title="Measure solid volume in a region"
local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain
local region = Region3.new(Vector3.new(-64, 0, -64), Vector3.new(64, 64, 64))
local voxels = terrain:ReadBuffer(region, 4)

local channels = voxels:ReadVoxelsAsync({ "SolidSdf", "SolidMaterialIndex" })
local size = voxels:GetSizeInVoxels()
local voxelCount = size.X * size.Y * size.Z

local solidCount = 0
for index = 0, voxelCount - 1 do
	if buffer.readf32(channels.SolidSdf, index * 4) > 0 then
		solidCount += 1
	end
end
print(`{solidCount} of {voxelCount} voxels are solid`)
```

## Normalize and unclamp

Every combining operation slightly distorts the distance values near the surface, and values written from scripts aren't always true distances. Over many operations, these errors can cause bumps and irregularities in the terrain surface.

- `VoxelBuffer:Normalize()` recomputes the solid and liquid distance values from the surface, without moving the surface. Call it after many combining operations, or after writing values that aren't true distances, such as values from noise.
- `Terrain:NormalizeAndDrawBuffer()` normalizes the source buffer and then draws it, in one call. Prefer it over a separate `Normalize()` and `DrawBuffer()` when the buffer is ready to draw. It leaves the normalized values in the source buffer.
- `VoxelBuffer:Unclamp()` extends distance values that are **clamped**, or cut off at a small maximum, out to their full distance from the surface, without changing values near the surface. Call it after writing clamped values, such as voxel data read with `Class.Terrain:ReadVoxelChannels()`, before you scale, rotate, or combine the buffer.

By default, `Terrain:ReadBuffer()` returns buffers that are already fully unclamped, so they don't need `Unclamp()`. A buffer read with a positive `unclampLimit` is unclamped only out to that limit. If you need its full distances, call `Unclamp()` before you scale, rotate, or combine it.

## Merge operations

The `mergeConfig` dictionary of a draw controls how the source buffer combines with the destination. It can contain the following keys; any key you leave out takes its default.

To see every operation side by side in Studio, run the [merge operations gallery](voxel-buffer-examples/merge-operations-gallery.md) example.

| Key         | Type                          | Default | Description                                                                                                                                                                              |
| ----------- | ----------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SolidOp`   | `TerrainSolidMergeOperation`  | `Union` | How the solid shape and material combine.                                                                                                                                                |
| `LiquidOp`  | `TerrainLiquidMergeOperation` | `None`  | How the liquid shape and material combine.                                                                                                                                               |
| `Magnitude` | `number`                      | `1`     | How strongly the solid and liquid operations apply, from `0` (no change) to `1` (full effect). Values between blend the shape of the terrain partway toward the result of the operation. |

<Alert severity="warning">
The behavior of `Magnitude` might change during the early access program. To avoid depending on it, leave it out of `mergeConfig` or set it to `1`.
</Alert>

### Solid operations

The following diagram shows a cross-section of each solid operation, merging a ball (the source) into a box (the destination).

<img src="../assets/modeling/terrain/voxel-buffers/Merge-Operations.svg" width="800" alt="Nine cross-sections of a box with a ball centered on its top face, one for each solid merge operation, colored by which shape each part of the result takes its material from." />

| Operation    | Effect                                                                                                                 | Example use                                                                      |
| ------------ | ---------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `None`       | Leaves the destination solid terrain unchanged.                                                                        | Draw only liquid.                                                                |
| `Source`     | Replaces the destination solid shape and material with the source.                                                     | Paste terrain exactly, replacing what's there.                                   |
| `Union`      | Adds the source shape to the destination. New volume takes the source material; existing terrain keeps its material.   | Stamp a mountain onto existing terrain, texturing only the new surfaces.         |
| `Place`      | Adds the source shape to the destination. Every voxel inside the source shape takes the source material.               | Stamp a feature that keeps its own materials where it overlaps existing terrain. |
| `Difference` | Removes the source shape from the destination. The carved surface takes the source material.                           | Carve a crater or valley lined with the source material.                         |
| `Dig`        | Removes the source shape from the destination, keeping the destination material.                                       | Dig into terrain to reveal the materials inside it.                              |
| `Intersect`  | Keeps only the destination terrain inside the source shape. Each voxel keeps the material of the surface it came from. | Trim terrain to a shape.                                                         |
| `Cut`        | Keeps only the destination terrain inside the source shape, keeping the destination material.                          | Trim terrain to a shape without changing its material.                           |
| `Paint`      | Changes the material inside the source shape without changing the surface. Air stays air.                              | Plant ore deposits inside terrain, or paint a material onto a surface.           |

### Liquid operations

| Operation    | Effect                                                                                       |
| ------------ | -------------------------------------------------------------------------------------------- |
| `None`       | Leaves the destination liquid unchanged.                                                     |
| `Source`     | Replaces the destination liquid shape with the source, and takes the source liquid material. |
| `Union`      | Adds the source liquid to the destination.                                                   |
| `Difference` | Removes the source liquid shape from the destination liquid.                                 |
| `Intersect`  | Keeps only the destination liquid inside the source liquid shape.                            |

## Parallel Luau

Most voxel buffer methods are safe to call from [Parallel Luau](../scripting/multithreading.md) while desynchronized, so you can build and draw buffers from several actors at once. Draws from different actors happen in the order the actors call them.

The following methods aren't safe to call while desynchronized. Call `Library.task.synchronize()` before calling them:

- `Terrain:CreateVoxelBuffer_beta()`
- `VoxelBuffer:ReadVoxelsAsync()`
- `Terrain:WaitForDrawsAsync()`

`Terrain:ReadBuffer()` is safe to call while desynchronized, and returns a new buffer, so actors can create buffers with it.

## Best practices

- **Reuse buffers.** Build a shape once and draw it many times, at different positions, angles, and scales.
- **Combine in buffers, then draw once.** Each terrain draw waits for the draws before it. Combining shapes in a buffer and drawing the result once is faster than drawing every shape into the terrain.
- **Keep buffers small.** Make buffers only as large as the shape, plus a margin of a few voxels so its surface isn't cut off at the edges. Memory and time grow with the number of voxels.
- **Use a coarser resolution for large features.** A resolution of `8` covers eight times the volume of `4` for the same buffer size.
- **Wait before reading terrain.** Call `Terrain:WaitForDrawsAsync()` before reading terrain with other methods, such as `Class.Terrain:ReadVoxels()`, if you need the draws to be complete.
- **Don't queue without limit.** Operations are queued faster than they run. In long loops, call `Terrain:WaitForDrawsAsync()` from time to time.

## Limits and errors

Methods check their arguments when you call them, and raise a Luau error right away if something is wrong. Because operations then run in the background, a queued operation never raises an error later.

<Alert severity="warning">
The following limits might change during the early access program. Avoid designing around their exact values.
</Alert>

| Limit                                                       | Value                        | Error when exceeded                                |
| ----------------------------------------------------------- | ---------------------------- | -------------------------------------------------- |
| Voxels in a buffer, or in a region passed to `ReadBuffer()` | 33,554,432                   | `VoxelBuffer is too large` / `Region is too large` |
| Queued operations                                           | 16,384                       | `Too many VoxelBuffer operations are pending`      |
| Terrain covered by one draw                                 | 65,536 terrain chunks        | `DrawBuffer covers more than 65536 terrain chunks` |
| Resolution                                                  | A power of two, at least `4` | `Resolution must be a power of 2`                  |

Other common errors:

| Error                                          | Cause                                                                                       |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `... requires smooth voxel terrain`            | The place isn't upgraded to smooth voxels. See [Requirements](#requirements).               |
| `VoxelBuffer's Terrain is not in a Workspace`  | The `Class.Terrain` that created the buffer isn't in the `Class.Workspace`.                 |
| `VoxelBuffer belongs to a different Terrain`   | The buffer was created by a different `Class.Terrain` than the one you're drawing into.     |
| `Buffer size does not match voxel region size` | A channel passed to `WriteVoxels()` doesn't have exactly one value per voxel of the buffer. |
| `VoxelBuffer operations were cancelled ...`    | Queued operations were discarded; see below.                                                |

When the terrain stops running its background work, such as when Studio switches between editing and playtesting, or when the `Class.Terrain` leaves the `Class.Workspace`, it discards any operations that haven't run yet. Buffers whose operations were discarded raise an error on every call until you call `Clear()` with a size, which resets them.

## Known limitations

- **Coarse draws over detailed terrain.** A draw at a coarser resolution than terrain already edited at a finer resolution can add terrain in that area, but can't remove or replace it. For example, a `Difference` draw at resolution `8` doesn't carve into terrain sculpted at resolution `4`. Draw at the finest resolution you've edited the area with.
- **Draws run one at a time.** Draws and reads on a `Class.Terrain` run one after another, so a very large draw delays every later draw and read, even in other parts of the world.
- **Large draws appear gradually.** The terrain applies a large draw over several frames.
- **Reading data back takes at least one frame.** `VoxelBuffer:ReadVoxelsAsync()` always yields.

## Examples

The following examples are complete scripts that you can paste into a place and run.

| Example                                                                       | Description                                                                                                          |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| [Procedural tube](voxel-buffer-examples/procedural-tube.md)                   | Merges 2,000 overlapping balls of terrain into one smooth, winding tube that loops back over itself.                 |
| [Merge operations gallery](voxel-buffer-examples/merge-operations-gallery.md) | Builds an exhibit for each merge operation, with cutaways that show the materials inside.                            |
| [Island scene](voxel-buffer-examples/island-scene.md)                         | Generates an island from a noise heightmap, surrounds it with an ocean, and carves a winding cave into its hillside. |

## API reference

### Terrain

#### Terrain:CreateVoxelBuffer_beta

<figcaption>
Terrain:CreateVoxelBuffer_beta(): `VoxelBuffer`
</figcaption>

Returns a new, empty voxel buffer that belongs to this `Class.Terrain`. Call `VoxelBuffer:Clear()` with a size before using it. Not safe to call while desynchronized.

See [Create and read buffers](#create-and-read-buffers).

#### Terrain:ReadBuffer

<figcaption>
Terrain:ReadBuffer(region: `Datatype.Region3`, resolution: `number`, unclampLimit: `number?`): `VoxelBuffer`
</figcaption>

Returns a new voxel buffer filled with a copy of the terrain in `region`. Returns immediately; the buffer fills in the background, and later operations on it wait for the read. The read sees every terrain draw called before it.

| Parameter      | Description                                                                                                                                                                                                                                                                                                              |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `region`       | The `Datatype.Region3` of the world to read, in studs. Must be aligned to the voxel grid at `resolution`.                                                                                                                                                                                                                |
| `resolution`   | The size of a voxel in studs. A power of two, at least `4`. Terrain that wasn't edited at this resolution is resampled to it.                                                                                                                                                                                            |
| `unclampLimit` | Optional. By default, or if `0` or less, distance values are fully unclamped. If greater than `0`, they're unclamped only out to this many voxels from the surface, and values farther away are set to this limit, which is faster for large regions. Limits below about `1.73` (the square root of 3) are raised to it. |

The buffer is `region.Size / resolution` voxels.

See [Create and read buffers](#create-and-read-buffers).

#### Terrain:DrawBuffer

<figcaption>
Terrain:DrawBuffer(cframe: `Datatype.CFrame`, scale: `number`, resolution: `number`, source: `VoxelBuffer`, mergeConfig: `TerrainMergeConfig`)
</figcaption>

Draws `source` into the terrain. Returns immediately; the draw runs in the background, after every earlier terrain draw and read, and after every earlier operation on `source`.

| Parameter     | Description                                                                                                        |
| ------------- | ------------------------------------------------------------------------------------------------------------------ |
| `cframe`      | A `Datatype.CFrame` for the world position and orientation, in studs, of the center of the drawn buffer.           |
| `scale`       | A positive number that scales the buffer evenly on all axes, in terrain voxels per buffer voxel.                   |
| `resolution`  | The size of a terrain voxel in studs, which chooses the detail level to draw into. A power of two, at least `4`.   |
| `source`      | The buffer to draw. Must belong to this `Class.Terrain`.                                                           |
| `mergeConfig` | How to combine the buffer with the terrain. See [Merge operations](#merge-operations). Pass `{}` for the defaults. |

See [Draw into terrain](#draw-into-terrain) and [Merge operations](#merge-operations).

#### Terrain:NormalizeAndDrawBuffer

<figcaption>
Terrain:NormalizeAndDrawBuffer(cframe: `Datatype.CFrame`, scale: `number`, resolution: `number`, source: `VoxelBuffer`, mergeConfig: `TerrainMergeConfig`)
</figcaption>

Normalizes `source` and then draws it, as `Terrain:DrawBuffer()` does. The normalized values stay in `source`. If the call raises an error, `source` is unchanged.

| Parameter     | Description                                                                                                        |
| ------------- | ------------------------------------------------------------------------------------------------------------------ |
| `cframe`      | A `Datatype.CFrame` for the world position and orientation, in studs, of the center of the drawn buffer.           |
| `scale`       | A positive number that scales the buffer evenly on all axes, in terrain voxels per buffer voxel.                   |
| `resolution`  | The size of a terrain voxel in studs, which chooses the detail level to draw into. A power of two, at least `4`.   |
| `source`      | The buffer to draw. Must belong to this `Class.Terrain`.                                                           |
| `mergeConfig` | How to combine the buffer with the terrain. See [Merge operations](#merge-operations). Pass `{}` for the defaults. |

See [Normalize and unclamp](#normalize-and-unclamp) and [Merge operations](#merge-operations).

#### Terrain:WaitForDrawsAsync

<figcaption>
Terrain:WaitForDrawsAsync()
</figcaption>

Yields until every terrain draw called before it is complete, including the operations those draws' source buffers were waiting on. Resumes immediately if no draw is pending. Not safe to call while desynchronized.

See [Operations are queued](#operations-are-queued).

#### Terrain:HasPendingDraws

<figcaption>
Terrain:HasPendingDraws(): `boolean`
</figcaption>

Returns `true` if any terrain draw isn't complete yet. Doesn't yield.

See [Operations are queued](#operations-are-queued).

### VoxelBuffer

A box of voxels, created by `Terrain:CreateVoxelBuffer_beta()` or `Terrain:ReadBuffer()`. A `VoxelBuffer` isn't an `Class.Instance`; it has no parent and is released when no script references it. Operations that are already queued finish even if you release the buffer.

#### VoxelBuffer:GetSizeInVoxels

<figcaption>
VoxelBuffer:GetSizeInVoxels(): `Datatype.Vector3`
</figcaption>

Returns the size of the buffer in voxels, including the effect of every operation queued so far. Doesn't yield.

See [Read voxel data](#read-voxel-data).

#### VoxelBuffer:Clear

<figcaption>
VoxelBuffer:Clear(sizeInVoxels: `Datatype.Vector3|Vector3?`)
</figcaption>

Sets every voxel to air, and optionally resizes the buffer.

| Parameter      | Description                                                                                                                                                                          |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sizeInVoxels` | Optional. A `Datatype.Vector3` with the new size of the buffer, in voxels. Each component is rounded down to a whole number of voxels. If you leave it out, the size doesn't change. |

See [Create and read buffers](#create-and-read-buffers).

#### VoxelBuffer:WriteVoxels

<figcaption>
VoxelBuffer:WriteVoxels(channels: `{ [string]: buffer }`)
</figcaption>

Replaces the contents of one or more channels. Channels you leave out are unchanged. Material slot indices are checked against the terrain's material slots when you call the method.

| Parameter  | Description                                                                                         |
| ---------- | --------------------------------------------------------------------------------------------------- |
| `channels` | A dictionary from [channel name](#channels) to a `Library.buffer` with exactly one value per voxel. |

The data is copied when you call the method, so you can change or reuse your buffers right away.

See [Channels](#channels) and [Draw into terrain](#draw-into-terrain).

#### VoxelBuffer:ReadVoxelsAsync

<figcaption>
VoxelBuffer:ReadVoxelsAsync(channelIds: `{ string }`): `{ [string]: buffer }`
</figcaption>

Yields until every earlier operation on the buffer has run, then returns a dictionary from each requested channel name to a new `Library.buffer` holding its data. Not safe to call while desynchronized.

| Parameter    | Description                                         |
| ------------ | --------------------------------------------------- |
| `channelIds` | An array of the [channel names](#channels) to read. |

See [Read voxel data](#read-voxel-data).

#### VoxelBuffer:DrawBuffer

<figcaption>
VoxelBuffer:DrawBuffer(cframe: `Datatype.CFrame`, scale: `number`, source: `VoxelBuffer`, mergeConfig: `TerrainMergeConfig`)
</figcaption>

Draws `source` into this buffer.

| Parameter     | Description                                                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `cframe`      | A `Datatype.CFrame` for the position and orientation of the center of `source`, relative to the center of this buffer, in voxels of this buffer. |
| `scale`       | A positive number that scales `source` evenly on all axes, in voxels of this buffer per voxel of `source`.                                       |
| `source`      | The buffer to draw. Can be this buffer. Must belong to the same `Class.Terrain`.                                                                 |
| `mergeConfig` | How to combine the buffers. See [Merge operations](#merge-operations).                                                                           |

See [Combine buffers](#combine-buffers) and [Merge operations](#merge-operations).

#### VoxelBuffer:FromHeightmap

<figcaption>
VoxelBuffer:FromHeightmap(heightMap: `Library.buffer`, width: `number`, height: `number`, heightMapRect: `Datatype.Rect`, offset: `number`, scale: `number`, slotIndex: `number`)
</figcaption>

Fills the buffer with terrain shaped by a heightmap.

| Parameter         | Description                                                                                                                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `heightMap`       | A `Library.buffer` of `width × height` 32-bit floats, in order of X first, then Z.                                                               |
| `width`, `height` | The number of samples along X and along Z.                                                                                                       |
| `heightMapRect`   | A `Datatype.Rect` for the area of the buffer, in voxels along X and Z, that the samples spread across. Heights are interpolated between samples. |
| `offset`          | The height, in voxels, of the bottom of the filled terrain and of a sample value of `0`.                                                         |
| `scale`           | The height, in voxels, that a sample value of `1` adds above `offset`.                                                                           |
| `slotIndex`       | The material slot to fill with. A water slot fills the liquid channels; any other slot fills the solid channels. Can't be `0` (air).             |

Only the channels of the chosen kind change: a solid slot replaces the solid shape and material, with air outside the heightmap, and leaves the liquid channels alone, and the reverse for a water slot.

Samples are spaced evenly from the near edge of `heightMapRect`, so the last sample falls one sample spacing short of its far edges, and terrain beyond the last sample stays empty.

The terrain is a closed shape with a top surface that follows the heights, a flat bottom at `offset`, and vertical sides at the edges of the heightmap. To include every surface of the shape, leave at least three voxels of air between the shape and the faces of the buffer.

See [Generate from a heightmap](#generate-from-a-heightmap).

#### VoxelBuffer:Normalize

<figcaption>
VoxelBuffer:Normalize()
</figcaption>

Recomputes the solid and liquid distance values from the surface without moving the surface. See [Normalize and unclamp](#normalize-and-unclamp).

See [Normalize and unclamp](#normalize-and-unclamp).

#### VoxelBuffer:Unclamp

<figcaption>
VoxelBuffer:Unclamp()
</figcaption>

Extends clamped solid and liquid distance values out to their full distance from the surface, without changing values near the surface. See [Normalize and unclamp](#normalize-and-unclamp).

See [Normalize and unclamp](#normalize-and-unclamp).
