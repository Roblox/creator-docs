---
title: Use 2D physics in your experience
description: Constrain assemblies to a plane so a 2D game keeps gravity, collisions, friction, materials, joints, and characters from the physics engine.
---

Roblox's [physics engine](../physics/index.md) is 3D, but you don't need a separate engine for a 2D game. Remove the third dimension from each assembly's motion and every other physics feature keeps working in your 2D world: gravity, collisions, friction, materials, joints, and characters.

This guide covers:

- Using `Class.PlaneConstraint` and `Class.AlignOrientation` to turn a 3D assembly into a 2D assembly.
- Choosing a plane orientation for side-view and top-down games.
- Adding the constraints in Studio for objects you place, and in a script for objects created at runtime, such as player avatars.
- Getting physical collision for 2D artwork.

It assumes you already have a 2D game with its own camera and controls.

## How constraints create a 2D plane

By default, an assembly can move along three axes and rotate around three axes. In 2D, you want the assembly to move only along the two axes of its plane, and you might want it to rotate only around the axis perpendicular to that plane. For example, a character's assembly in a side-scroller might still need to turn to face left, right, or toward the screen.

A `Class.PlaneConstraint` keeps one attachment on a plane that passes through another attachment, perpendicular to that attachment's primary axis. It doesn't restrict rotation, so an assembly that's only plane-constrained can still turn out of the plane. `Class.AlignOrientation` covers that: it keeps the assembly's primary axis parallel to the plane's normal and leaves rotation around that axis completely free.

<video src="../assets/physics/2d-physics/plane-crate-push.mp4" controls width="90%" alt="A crate gets the same diagonal push twice. With the plane constraint enabled, only the portion of the push within the plane has any effect. With it disabled, the crate leaves the plane."></video>

Above, a crate gets the same diagonal push twice. With the plane constraint enabled, only the portion of the push within the plane has any effect. With it disabled, the crate leaves the plane.

| Constraint                                                             | Removes                                           | Keeps                                      |
| ---------------------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------ |
| `Class.PlaneConstraint`                                                | Movement along the plane's normal                 | Movement in any direction within the plane |
| `Class.AlignOrientation` with `AlignType` set to `PrimaryAxisParallel` | Rotation that tilts the assembly out of the plane | Spinning around the plane's normal         |

<video src="../assets/physics/2d-physics/plane-angle-view.mp4" controls width="90%" alt="Seen from an angle, every assembly stays on one plane while it falls, tumbles, rolls, and collides."></video>

Seen from an angle, every assembly stays on one plane while it falls, tumbles, rolls, and collides.

## Choose a plane orientation

The plane is defined by one `Class.Attachment`, here called **PlaneNormal**, whose primary axis points along the plane's normal. Choose an orientation based on your game's view:

| View                                  | Plane                       | PlaneNormal orientation | AlignOrientation.PrimaryAxis | Notes                                                                                                                                                     |
| ------------------------------------- | --------------------------- | ----------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Side view (platformer, side-scroller) | Vertical, facing the camera | `0, -90, 0`             | `0, 0, 1`                    | Gravity acts within the plane, so assemblies fall, stack, and roll as usual.                                                                              |
| Top-down                              | Horizontal                  | `0, 0, 90`              | `0, 1, 0`                    | Gravity presses bodies into a floor part. The floor's material controls how quickly they slow down. Place the plane at the height of the bodies' centers. |

<video src="../assets/physics/2d-physics/plane-orientation-diagram.mp4" controls width="60%" alt="A PlaneNormal attachment rotated to the side-view and top-down orientations from the table above."></video>

Put **PlaneNormal** on an anchored part you already have, such as a floor part, and position it so the plane passes through your assemblies' centers. One **PlaneNormal** attachment can serve every assembly in the scene.

## Add plane constraints to placed assemblies

Use this flow for assemblies you place in the workspace ahead of time. It uses the [Explorer](../studio/explorer.md) and [Properties](../studio/properties.md) windows and the Model tab's constraint picker. [Mechanical constraints](../physics/mechanical-constraints.md) covers these tools in more detail. Enable Constraint Details to visualize your attachments and their connections while you work.

1. Add the plane's attachment:
   1. Insert an `Class.Attachment` into your ground part and rename it **PlaneNormal**.
   1. Rotate its **Orientation** for your preferred view, using the table above. The **Axis** shows the plane's normal, such as `0, 0, 1` for a side view.
   1. If needed, change its **Position** so the plane passes through the center of where you want your parts to be positioned along the third dimension.
1. Add the assembly's attachment:
   1. Insert an `Class.Attachment` into one part of each assembly you want fixed to the plane.
   1. Rotate its **Orientation** to match the **PlaneNormal** attachment, so its **Axis** also points along the plane's normal.
1. Constrain the assembly to the plane:
   1. Insert a `Class.PlaneConstraint` into one part of each assembly you want fixed to the plane.
   1. Set **Attachment0** to **PlaneNormal**, which defines the plane, and **Attachment1** to the assembly's attachment.
1. Keep the assembly's rotation in the plane:
   1. Insert an `Class.AlignOrientation` into one part of each assembly you want to prevent from rotating outside the plane.
   1. Set **Mode** to `Enum.OrientationAlignmentMode.OneAttachment|OneAttachment` and **Attachment0** to the part's attachment.
   1. Set **AlignType** to `Enum.AlignType.PrimaryAxisParallel|PrimaryAxisParallel` and **PrimaryAxis** to the same value as the **Axis** of **PlaneNormal**.
   1. Turn on **RigidityEnabled** so the assembly never tilts out of the plane.

Once one assembly is set up, you can copy and paste it to make more. Each copy keeps its attachment and constraints, which still point at the same **PlaneNormal**.

## Constrain avatars at runtime

Some assemblies don't exist until the game runs, so you can't set them up in Studio at edit time. The main example is the player's avatar, which is created each time the player spawns. Constrain it in a server script whenever `Class.Player.CharacterAdded|CharacterAdded` fires:

```lua title="ConstrainAvatarsToPlane"
local Players = game:GetService("Players")

local planeNormal = workspace.Level.Ground.PlaneNormal

local function constrainToPlane(character)
	local root = character:WaitForChild("HumanoidRootPart")
	local attachment = Instance.new("Attachment")
	attachment.Parent = root
	local plane = Instance.new("PlaneConstraint")
	plane.Attachment0 = planeNormal
	plane.Attachment1 = attachment
	plane.Parent = root
end

local function onPlayerAdded(player)
	player.CharacterAdded:Connect(constrainToPlane)
	if player.Character then
		task.spawn(constrainToPlane, player.Character)
	end
end

Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in Players:GetPlayers() do
	onPlayerAdded(player)
end
```

<video src="../assets/physics/2d-physics/avatar-plane-demo.mp4" controls width="90%" alt="The player's avatar pushes a crate, hops onto the crates, and jumps back down, staying in the plane."></video>

<Alert severity="info">
Avatars only need the plane constraint. Their `Class.Humanoid` or other character controller already keeps them upright, and in a side view it needs to turn the avatar to face left or right, which an `Class.AlignOrientation` constraint would prevent.
</Alert>

## Attach 2D artwork to an assembly

In Roblox, one part can be both the visual and the collider, so you rarely need a separate visual part and collision part. The assembly's shape and size are its collision shape. To show 2D artwork instead, put an image on a part in your assembly and set **Transparency** to `1`. The part still collides, so keep its shape close to the artwork's outline.

As usual, an assembly's behavior is determined by its parts' [material](../parts/materials.md), such as Wood, Rubber, or Ice. You can also set `Class.BasePart.CustomPhysicalProperties|CustomPhysicalProperties` to set a specific density, friction, and elasticity. This keeps your parts meaningful to other systems, such as footstep sounds.

<video src="../assets/physics/2d-physics/crate-artwork-swap.mp4" controls width="90%" alt="A crate part with its image on the front face, switching between the part visible and the part fully transparent so only the flat artwork shows."></video>

There are several ways to put an image on a part:

| Method                                    | How it works                                                                                                                                                                                               | Best for                                                                                                                  |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `Class.SurfaceGui` + `Class.ImageLabel`   | Draws a GUI on one face of the part, so it moves and rotates with the assembly, with control over how much scene lighting affects it.                                                                      | Sprites that should spin and tumble with their assembly.                                                                  |
| `Class.BillboardGui` + `Class.ImageLabel` | Draws a GUI at the part's position, facing the camera and automatically aligned to screen pixels, so unrotated art looks sharper than on a `Class.SurfaceGui`. It doesn't rotate, even when its part does. | Crisp sprites that should stay upright, such as characters, pickups, or labels.                                           |
| `Class.ScreenGui` + `Class.ImageLabel`    | Draws the image as screen UI. A script positions and rotates it every frame from the assembly's screen position, using `Class.Camera:WorldToViewportPoint()`.                                              | Maximum control over how sprites are drawn and layered, in exchange for a script that keeps each image bound to its part. |

Turning on **AlwaysOnTop** makes any GUI keep its original colors exactly, and a `Class.BillboardGui` then aligns to the final screen pixels, so it can look even clearer. The tradeoff is that the GUI draws over every 3D object, so walls and other assemblies can no longer pass in front of it.
