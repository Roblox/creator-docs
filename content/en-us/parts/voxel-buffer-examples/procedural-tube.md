---
title: Voxel buffer example - Procedural tube
description: Merge 2,000 overlapping balls of terrain into one smooth, winding tube that loops back over itself, by drawing a single voxel buffer many times.
---

<Alert severity="warning">
Voxel buffers are part of the **Terrain** [Early Access Program](../../early-access-programs.md) and work only in places upgraded to smooth voxels. See [Voxel buffers](../terrain-voxel-buffers.md#requirements) for requirements.
</Alert>

This example draws a ball of terrain 2,000 times along a looping path through the air. The overlapping balls merge into one smooth, snake-like tube of sand that winds through the air and loops back over itself, swelling and narrowing along its length as the balls grow and shrink.

<figure>
<img src="../../assets/modeling/terrain/voxel-buffers/Procedural-Tube.jpg" width="800" alt="A smooth tube of sand terrain that winds through the air and loops back over itself, with bulging and narrow sections." />
<figcaption>The finished tube.</figcaption>
</figure>

It shows how to:

- Describe a shape with signed distance values and write them into a buffer.
- Draw the same buffer many times, at different positions and scales.
- Queue many draws without freezing the experience, and wait for them to finish.

## How it works

### Build the ball once

The `createBall()` function describes a ball with a **signed distance** for each voxel: the ball's radius minus the distance from the voxel to the center of the buffer. The value is positive inside the ball, negative outside it, and zero on its surface. See [Shape: signed distance](../terrain-voxel-buffers.md#shape-signed-distance) for more about these values.

The distance is measured from the center of each voxel, half a voxel in from its corner, so the ball sits exactly in the middle of the buffer. The buffer is a few voxels wider than the ball, so there's air on every side and the ball's surface isn't cut off at the edges.

Each voxel also gets the index of a material slot, which the script assigns to sand with `Class.Terrain:SetMaterialSlot()`. Every voxel gets the same material; voxels outside the ball are air because of their negative distance, whatever their material.

The function writes both channels to the buffer with `VoxelBuffer:WriteVoxels()`. Voxels are stored in order of X first, then Y, then Z, which is the order of the nested loops.

### Draw it many times

The main loop moves along a path made of three sine waves with different speeds, one per axis, which loops through a 400-stud cube around the origin. At each step, it draws the ball with `Terrain:DrawBuffer()`:

- The `Datatype.CFrame` places the center of the ball at the current point on the path.
- The scale varies between `0.75` and `2.75`, so the tube swells and narrows along its length. A ball with a radius of 5 voxels at full detail is 20 studs in radius at a scale of `1`.
- The `Union` merge operation adds each ball to the terrain without replacing the terrain that's already there.

Drawing a buffer doesn't change it, so the script builds the ball only once. Drawing an existing buffer is much faster than building a new one.

### Queue draws, then wait

Each `DrawBuffer()` call queues a draw and returns immediately, so the loop finishes in a moment even though it queues 2,000 draws. The terrain applies them in order over the next several frames, and the tube grows while you watch.

<figure>
<img src="../../assets/modeling/terrain/voxel-buffers/Procedural-Tube-Character.jpg" width="800" alt="A character standing on one of the tube sections, with larger sections arching overhead." />
<figcaption>A character standing on the tube, for scale.</figcaption>
</figure>

At the end, `Terrain:WaitForDrawsAsync()` yields until every queued draw has reached the terrain. Use it whenever later code needs the finished result.

## Run the example

1. Open a copy of a place that's [upgraded to smooth voxels](../terrain-voxel-buffers.md#requirements).
2. In the [Explorer](../../studio/explorer.md), hover over **ServerScriptService**, click **&CirclePlus;**, and insert a **Script**.
3. Paste the following code into the script.
4. Start a playtest. The tube appears around the origin. Changes made during a playtest are discarded when you stop it.

```lua title="Procedural tube"
--!strict

-- Draws overlapping terrain balls of varying size along a looping path, which
-- merge into one winding tube.
-- The ball shape is built once in a voxel buffer, then drawn many times.

local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain

local RESOLUTION = 4 -- Full detail; each voxel is 4×4×4 studs
local BALL_RADIUS = 5 -- In voxels
local PATH_EXTENT = 200 -- How far the path reaches from the origin, in studs

-- Slots 23 to 63 are free for custom materials. This sample assumes slot 25 is unused.
local MATERIAL_SLOT = 25
terrain:SetMaterialSlot(MATERIAL_SLOT, Enum.Material.Sand, "", terrain:GetMaterialColor(Enum.Material.Sand))

-- Returns a voxel buffer holding a solid ball with the given radius, in voxels
local function createBall(radius: number): VoxelBuffer
	-- Leave a margin of air around the ball so its surface fits inside the buffer
	local width = radius * 2 + 3
	local voxelCount = width * width * width
	local center = width / 2

	-- One 32-bit float of signed distance and one byte of material per voxel
	local solidSdf = buffer.create(voxelCount * 4)
	local materials = buffer.create(voxelCount)
	buffer.fill(materials, 0, MATERIAL_SLOT)

	-- Voxels are stored X first, then Y, then Z
	local index = 0
	for z = 0, width - 1 do
		for y = 0, width - 1 do
			for x = 0, width - 1 do
				-- Measure from the voxel center, half a voxel in from its corner
				local offset = Vector3.new(x + 0.5 - center, y + 0.5 - center, z + 0.5 - center)
				-- Positive inside the ball, negative outside, and zero on its surface
				buffer.writef32(solidSdf, index * 4, radius - offset.Magnitude)
				index += 1
			end
		end
	end

	local ball = terrain:CreateVoxelBuffer_beta()
	ball:Clear(Vector3.new(width, width, width))
	ball:WriteVoxels({
		SolidSdf = solidSdf,
		SolidMaterialIndex = materials,
	})
	return ball
end

-- Returns a point on a path that loops through a 400-stud cube around the origin
local function getPathPosition(t: number): Vector3
	return Vector3.new(
		math.sin(t * 0.153) * PATH_EXTENT,
		math.sin(t * 0.12) * PATH_EXTENT,
		math.sin(t * 0.39) * PATH_EXTENT
	)
end

local ball = createBall(BALL_RADIUS)

-- Each draw is queued and returns immediately, so this loop doesn't freeze the
-- experience. The terrain applies the draws in order over the next several frames.
for t = 0, 100, 0.05 do
	-- Scale each ball to between 0.75 and 2.75 times its original size
	local scale = math.sin(t) + 1.75
	terrain:DrawBuffer(CFrame.new(getPathPosition(t)), scale, RESOLUTION, ball, {
		SolidOp = Enum.TerrainSolidMergeOperation.Union,
	})
end

-- Yields until every draw above has reached the terrain
terrain:WaitForDrawsAsync()
print("Finished drawing the tube")
```

## Try changes

- **Carve a tunnel.** Fill the area with terrain first, then change the merge operation to `Dig`. The tube becomes a winding tunnel that keeps the terrain's own materials.
- **Line the tunnel.** Use `Difference` instead of `Dig`. The tunnel walls take the ball's material.
- **Change the path.** Edit `getPathPosition()`. Positions are in studs, and the path can go anywhere the terrain can.
