---
title: Voxel buffer example - Island scene
description: Generate an island from a noise heightmap, surround it with an ocean, and carve a winding cave into its hillside with voxel buffers.
---

<Alert severity="warning">
Voxel buffers are part of the **Terrain** [Early Access Program](../../early-access-programs.md) and work only in places upgraded to smooth voxels. See [Voxel buffers](../terrain-voxel-buffers.md#requirements) for requirements.
</Alert>

This example builds a complete island scene from three voxel buffers: an ocean, a grassy island generated from layers of noise, and a winding cave carved into the island's hillside.

<figure>
<img src="../../assets/modeling/terrain/voxel-buffers/Island-Scene.jpg" width="800" alt="A grassy island with several hills, surrounded by ocean, with a dark cave entrance in one hillside." />
<figcaption>The finished island. The cave entrance is the small dark opening near the center of the front hillside.</figcaption>
</figure>

It shows how to:

- Create material slots for a scene with `Class.Terrain:SetMaterialSlot()`.
- Generate terrain from a heightmap built in a script.
- Build a complex shape in a buffer from many smaller draws, then carve it into the terrain in one draw.
- Combine solid and liquid terrain.

## How it works

### Material slots

The script assigns its own [material slots](../terrain-voxel-buffers.md#materials): slot 23 for the island's grass and slot 24 for the basalt that lines the cave. Slots 23 to 63 are free for custom materials, so assigning them doesn't restyle any default material. The script assumes both slots are unused in your place.

### Ocean

`createWaterBox()` fills a buffer with a box of water. It uses the same distance-function approach as the [merge operations gallery](merge-operations-gallery.md), and writes only the liquid channel, so the water uses the default water material.

The ocean is 512 voxels across, which is 2,048 studs at full detail, and 32 voxels deep. It covers the whole area of the island, so the water also lies under the island's terrain.

### Island

`createIsland()` builds a heightmap with one height per voxel column, in voxels, by layering noise:

1. Rolling hills from 20 to 100 voxels high.
2. A slope that lowers the land toward the edges of the buffer, so the island is surrounded by water.
3. Large-scale variation, so some parts of the island are higher than others.
4. Fine detail: rocky bumps on high ground, and small ripples everywhere else.

Every height is at least one voxel, which leaves a thin sea floor under the ocean.

`VoxelBuffer:FromHeightmap()` turns the heights into terrain. With an offset of `0` and a scale of `1`, it uses the heights as they are. The island buffer is 512&times;128&times;512 voxels, which is the largest size a buffer can have.

### Cave

`createCave()` builds the cave in its own buffer before it touches the terrain. It draws a small basalt ball 48 times into the cave buffer with the `Union` operation, at positions and sizes from smooth noise, so the balls merge into one winding tunnel.

The script then draws the whole cave into the terrain once, with the `Difference` operation, which removes the cave's shape from the island and lines the walls with basalt. Combining the shape in a buffer first and drawing it once is faster than drawing every ball into the terrain.

The cave position suits the island generated with the default seeds. Because the ocean reaches under the island, the parts of the cave below sea level fill with water.

<figure>
<img src="../../assets/modeling/terrain/voxel-buffers/Island-Scene-Cave.jpg" width="800" alt="The cave entrance in a grassy hillside, lined with dark basalt, with water inside the tunnel and the ocean in the distance." />
<figcaption>The cave entrance, with water in the flooded part of the tunnel.</figcaption>
</figure>

## Run the example

1. Open a copy of a place that's [upgraded to smooth voxels](../terrain-voxel-buffers.md#requirements).
2. In the [Explorer](../../studio/explorer.md), hover over **ServerScriptService**, click **&CirclePlus;**, and insert a **Script**.
3. Paste the following code into the script.
4. Start a playtest. The island appears around the origin. Changes made during a playtest are discarded when you stop it.

```lua title="Island scene"
--!strict

-- Builds an island scene from three voxel buffers: an ocean, an island
-- generated from a noise heightmap, and a winding cave carved into the island.

local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain

local RESOLUTION = 4 -- Full detail; each voxel is 4×4×4 studs
local BUFFER_MARGIN = 8 -- Voxels of air around each shape inside its buffer
local ISLAND_SIZE = Vector3.new(512, 128, 512) -- In voxels
local OCEAN_SIZE = Vector3.new(512, 32, 512) -- In voxels
local ISLAND_SEED = 612 -- Try other seeds, such as 553, for different islands
local CAVE_SEED = 5163

-- Slots 23 to 63 are free for custom materials. This sample assumes slots 23 and 24 are unused.
local GRASS_SLOT = 23
local CAVE_WALL_SLOT = 24
terrain:SetMaterialSlot(GRASS_SLOT, Enum.Material.Grass, "", terrain:GetMaterialColor(Enum.Material.Grass))
terrain:SetMaterialSlot(CAVE_WALL_SLOT, Enum.Material.Basalt, "", terrain:GetMaterialColor(Enum.Material.Basalt))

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

-- Returns a buffer holding a solid ball with the given radius, in voxels
local function createBall(radius: number, slot: number): VoxelBuffer
	local size = Vector3.one * (radius * 2 + BUFFER_MARGIN)
	local sdf = createSdf(size, function(offset)
		return radius - offset.Magnitude
	end)
	local materials = buffer.create(size.X * size.Y * size.Z)
	buffer.fill(materials, 0, slot)

	local ball = terrain:CreateVoxelBuffer_beta()
	ball:Clear(size)
	ball:WriteVoxels({
		SolidSdf = sdf,
		SolidMaterialIndex = materials,
	})
	return ball
end

-- Returns a buffer holding a box of water with the given size, in voxels
local function createWaterBox(boxSize: Vector3): VoxelBuffer
	local size = boxSize + Vector3.one * BUFFER_MARGIN
	-- The standard box distance function, negated so it's positive inside the box
	local sdf = createSdf(size, function(offset)
		local q = offset:Abs() - boxSize / 2
		return -(q:Max(Vector3.zero).Magnitude + math.min(math.max(q.X, q.Y, q.Z), 0))
	end)

	local water = terrain:CreateVoxelBuffer_beta()
	water:Clear(size)
	-- Writing only the liquid channel makes water with the default water material
	water:WriteVoxels({ LiquidSdf = sdf })
	return water
end

-- Eases a value from 0 to 1 smoothly at both ends
local function smoothStep(t: number): number
	return t * t * (3 - 2 * t)
end

-- Returns a buffer holding an island generated from layers of noise, with
-- one height per voxel column, in voxels
local function createIsland(size: Vector3, seed: number): VoxelBuffer
	local heights = buffer.create(size.X * size.Z * 4)

	-- Heights are stored X first, then Z
	local index = 0
	for z = 0, size.Z - 1 do
		for x = 0, size.X - 1 do
			-- Position from -1 to 1 across the buffer, with 0 at the center
			local position = Vector2.new(x / size.X, z / size.Z) * 2 - Vector2.one
			-- Rolling hills from 20 to 100 voxels high
			local height = smoothStep((math.noise(x * 0.02, z * 0.02, seed) * 0.5 + 0.5) ^ 4) * 80 + 20
			-- Raise the land, then slope it down toward the edges of the buffer
			height = (height + 120) * math.max(0, 1 - position.Magnitude)
			-- Vary the height across the island
			height *= math.noise(x * 0.007135, z * 0.007135, seed) + 0.5
			-- Add rocky bumps on high ground and small ripples everywhere else
			height += math.noise(x * 0.215, z * 0.215, seed) * 3 * math.clamp((height - 20) / 30, 0, 1)
			height += math.noise(x * 0.115, z * 0.115, seed) * 2
			height += math.noise(x * 0.415, z * 0.415, seed) * 0.7 * math.clamp((height - 3) / 20, 0, 1)
			-- Keep a sea floor at least one voxel thick
			buffer.writef32(heights, index * 4, math.max(height, 1))
			index += 1
		end
	end

	local island = terrain:CreateVoxelBuffer_beta()
	island:Clear(size)
	-- An offset of 0 and a scale of 1 use the heights as they are, in voxels
	island:FromHeightmap(heights, size.X, size.Z, Rect.new(0, 0, size.X - 1, size.Z - 1), 0, 1, GRASS_SLOT)
	return island
end

-- Returns a buffer holding a winding cave, made of overlapping balls of
-- different sizes merged into one shape
local function createCave(seed: number): VoxelBuffer
	local cave = terrain:CreateVoxelBuffer_beta()
	cave:Clear(Vector3.new(128, 128, 128))
	local ball = createBall(2, CAVE_WALL_SLOT)

	local ballCount = 48
	for i = 0, ballCount - 1 do
		-- Smooth noise along the chain places each ball near the one before it.
		-- Positions are in voxels from the center of the cave buffer.
		local t = i / ballCount * 1.5
		local x = math.noise(t, 0.513, seed) * 64
		local z = math.noise(t, 0.115, seed) * 64
		local y = math.noise(x * 0.1, z * 0.1, seed) * 5
		local scale = math.noise(x * 0.1, z * 0.1, seed * 512) * 2 + 2.25
		cave:DrawBuffer(CFrame.new(x, y, z), scale, ball, {
			SolidOp = Enum.TerrainSolidMergeOperation.Union,
		})
	end
	return cave
end

local ocean = createWaterBox(OCEAN_SIZE)
local island = createIsland(ISLAND_SIZE, ISLAND_SEED)
local cave = createCave(CAVE_SEED)

-- Center the ocean 10 voxels below the origin, so its surface is 6 voxels above it
terrain:DrawBuffer(CFrame.new(0, -10 * RESOLUTION, 0), 1, RESOLUTION, ocean, {
	LiquidOp = Enum.TerrainLiquidMergeOperation.Source,
})

-- Rest the bottom of the island buffer on the origin
terrain:DrawBuffer(CFrame.new(0, ISLAND_SIZE.Y / 2 * RESOLUTION, 0), 1, RESOLUTION, island, {
	SolidOp = Enum.TerrainSolidMergeOperation.Union,
})

-- Carve the cave into a hillside of the island generated with the default seeds.
-- Difference lines the cave walls with the ball's basalt.
terrain:DrawBuffer(CFrame.new(-789.4, 40, 285), 1, RESOLUTION, cave, {
	SolidOp = Enum.TerrainSolidMergeOperation.Difference,
})
```

## Try changes

- **Generate a different island.** Change `ISLAND_SEED`. Each seed gives a different coastline and set of hills. Move the cave to match, or remove it.
- **Make the cave longer.** Increase the ball count in `createCave()`, and multiply `t` by a larger number so the balls spread further apart.
- **Raise the sea level.** Draw the ocean higher, or make `OCEAN_SIZE` deeper, to flood the lowlands.
