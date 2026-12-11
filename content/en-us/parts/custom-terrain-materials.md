---
title: Custom terrain materials
description: Enable Expanded Terrain to paint up to 62 custom materials onto terrain and take advantage of terrain performance improvements.
---

**Custom terrain materials** let you define up to 62 paintable materials for terrain so you can build distinct environments within a single place or add more color and variety to an existing landscape. Each material can use a custom color and an optional `Class.MaterialVariant` for custom textures.

## Enable Expanded Terrain

Expanded Terrain is off by default and is enabled per place. Enabling it swaps the terrain backend, so the place must reopen for the change to take effect.

In addition to custom materials, Expanded Terrain includes rendering, storage, and delivery improvements that significantly reduce terrain's contribution to place file size and improve terrain streaming and load times.

If you edited a place with custom terrain materials during the Early Access program, you still need to set **Expanded Terrain** to **Enabled** on `Class.Workspace`. Otherwise, custom materials might appear as grass.

The Terrain Editor and the Terrain Material Manager show custom terrain materials only in places with Expanded Terrain enabled. [Scripts](#script-custom-terrain-materials) can create and paint them in any place.

To enable Expanded Terrain in a place:

1. In a place in Studio, go to the [Explorer](../studio/explorer.md) and select `Class.Workspace`.
2. In the [Properties](../studio/properties.md) window, set **Expanded Terrain** to **Enabled**.
3. In the **Restart Place** dialog, click **Restart**.

If the place is saved to Roblox or to a file, **Restart** saves the place and reopens it for you. If the place has never been saved, Studio closes it instead, and you need to reopen it from the start screen. To apply the change later, click **Restart Later**, then save, close, and reopen the place yourself.

## Create custom terrain materials

You can create custom terrain materials from the Terrain Editor's material picker:

1. Open the **Terrain Editor** and choose a tool with a material picker: **Draw**, **Sculpt**, **Paint**, **Fill**, or **Import**.
2. Open the material picker, labeled **Material** (**Default Material** in the **Import** tool), or **Replace** and **With** in Replace mode.
3. Click the **+** icon (**Create Terrain Material**).
4. Enter a **Name** and choose a **Base Material**. You can choose a **Material Variant** to apply custom textures, or adjust the **Color** to tint the material. Then click **Create**.
5. Draw, sculpt, paint, fill, or import with the new material.

<img src="../assets/modeling/terrain/Create-Terrain-Material.png" width="700" alt="Create Terrain Material dialog with a name, base material, optional material variant, and color tint." />

You can also use custom terrain materials in the **Replace** mode of the **Paint** and **Fill** tools to swap one material for another without changing the rest of the terrain.

Custom terrain materials support multiple color variations of both default terrain materials and custom `Class.MaterialVariant|MaterialVariants`. For example, you can create several shades of grass in the same place instead of overriding a single base material globally.

To create a `Class.MaterialVariant` for use with terrain materials, see [Custom materials](../parts/materials.md#custom-materials). You can also generate variants with the [Material Generator](../studio/material-generator.md).

## Manage terrain materials

Use the **Terrain Material Manager** to add, duplicate, delete, or edit terrain materials for a place.

Open the manager from **Window** ⟩ **3D**, or right-click a material in the Terrain Editor material picker and select **Edit in Terrain Material Manager**.

<img src="../assets/modeling/terrain/Terrain-Material-Manager.png" width="480" alt="Terrain Material Manager window showing terrain materials arranged by slot." />

When you change a material's settings, such as its color, the update applies immediately to all terrain that uses that material. If you delete a material that the terrain still uses, the affected terrain turns bright purple so you can identify and replace it. To repaint it, use **Replace** mode in the **Paint** or **Fill** tool and select **Target missing materials**.

Each material uses one of the place's 62 editable slots, and the 21 default materials use 21 of them, so a new place has room for 41 custom materials. A new material takes the lowest free slot. You can also edit or delete a default material. Before you delete one, Studio asks you to confirm, because scripts and third-party terrain plugins that use that material might stop working as expected.

## Script custom terrain materials

Terrain stores each voxel's material as a **slot** index from 0 to 63:

- Slot 0 is `Enum.Material.Air|Air` and slot 1 is `Enum.Material.Water|Water`. You can't change either.
- Slots 2 to 22 hold the default terrain materials. Methods that take an `Enum.Material`, such as `Class.Terrain:FillBlock()|FillBlock()`, `Class.Terrain:ReplaceMaterial()|ReplaceMaterial()`, and `Class.Terrain:WriteVoxels()|WriteVoxels()`, write these slots.
- Slots 23 to 63 are free for custom materials.

To create a custom material, call `Class.Terrain:SetMaterialSlot()|SetMaterialSlot()` with a free slot, a base material, the name of a `Class.MaterialVariant` in `Class.MaterialService` whose `Class.MaterialVariant.BaseMaterial|BaseMaterial` matches (or an empty string for none), and a tint color. `Class.Terrain:GetMaterialSlot()|GetMaterialSlot()` returns `nil` for a free slot.

To paint with a custom material, write its slot index to the `SolidMaterialIndex` channel with `Class.Terrain:WriteVoxelChannels()|WriteVoxelChannels()`. To read slots back, read the same channel with `Class.Terrain:ReadVoxelChannels()|ReadVoxelChannels()`. The `SolidMaterial` channel and `Class.Terrain:ReadVoxels()|ReadVoxels()` report every custom material as `Enum.Material.Grass|Grass`.

```lua title="Paint one cliff with a custom material"
local Workspace = game:GetService("Workspace")

local terrain = Workspace.Terrain

-- Find a slot that no material uses yet
local slot
for index = 23, 63 do
	if terrain:GetMaterialSlot(index) == nil then
		slot = index
		break
	end
end
assert(slot, "All terrain material slots are in use")

-- Rock, tinted red, without a MaterialVariant
terrain:SetMaterialSlot(slot, Enum.Material.Rock, "", Color3.fromRGB(190, 90, 60))

-- Repaint only the rock in a region aligned to the voxel grid
local region = Region3.new(Vector3.new(40, 0, -40), Vector3.new(88, 40, 40)):ExpandToGrid(4)
local voxels = terrain:ReadVoxelChannels(region, 4, { "SolidMaterial", "SolidMaterialIndex", "SolidOccupancy" })
local size = voxels.Size
for x = 1, size.X do
	for y = 1, size.Y do
		for z = 1, size.Z do
			if voxels.SolidMaterial[x][y][z] == Enum.Material.Rock then
				voxels.SolidMaterialIndex[x][y][z] = slot
			end
		end
	end
end
terrain:WriteVoxelChannels(region, 4, {
	SolidMaterialIndex = voxels.SolidMaterialIndex,
	SolidOccupancy = voxels.SolidOccupancy,
})
```

Keep the following in mind when you script terrain materials:

- Slots work whether or not **Expanded Terrain** is enabled. Scripts can't read or change that setting, so don't check it before you use slots.
- Writing the index of a slot that was never set throws an error. You can still write the index of a slot you freed with `Class.Terrain:ResetMaterialSlot()|ResetMaterialSlot()`, and its terrain stays bright purple.
- `Class.Terrain:ReplaceMaterial()|ReplaceMaterial()` replaces only default materials. It leaves custom materials alone, even ones with the same base material.
- `Class.Terrain:SetMaterialColor()|SetMaterialColor()` changes a default material's color everywhere, and doesn't affect custom materials.
- Calling `Class.Terrain:SetMaterialSlot()|SetMaterialSlot()` on slots 2 to 22 restyles that default material everywhere, and methods that take an `Enum.Material` keep writing the restyled slot. To give one area its own look, use a free slot instead.
- `Class.Terrain:ResetMaterialSlot()|ResetMaterialSlot()` frees a slot. Terrain that still uses it turns bright purple until you repaint it.
- If you delete a `Class.MaterialVariant` that a slot uses, the slot keeps its base material and tint but loses the variant. Creating a variant with the same name doesn't restore it, so call `Class.Terrain:SetMaterialSlot()|SetMaterialSlot()` again.

## Limitations

- Custom physical properties on a `Class.MaterialVariant` aren't yet respected by custom terrain material slots.
- Editing terrain in Team Create might introduce meshing or visual bugs.
- In Team Create places, the restart prompt after changing **Expanded Terrain** isn't enough to apply the change. Exit the place and wait about 15 seconds before reopening it.
- When [streaming](../workspace/streaming/) is enabled with a small streaming radius, thin terrain features (less than 16 voxels thick) might disappear on the client or in playtesting. To fix this, add thickness to the terrain. With Expanded Terrain, making terrain thinner than 16 voxels saves little or no memory, so thinning terrain isn't recommended as a memory optimization.
- Colormap import matches each pixel to the nearest current color among the place's terrain materials, including custom materials, instead of the fixed [color key](../parts/terrain.md#heightmaps-and-colormaps). With default colors, solid materials match the color key, but changing or adding materials changes which pixels map to them.
