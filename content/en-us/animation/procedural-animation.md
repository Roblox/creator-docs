---
title: Procedural animation
description: Learn best practices for layering scripted offsets, such as aiming, leaning, and recoil, on top of the poses that an Animator plays.
---

<Alert severity="warning">
The techniques on this page require `Class.Workspace.UseFixedSimulation` to be enabled. `Class.RunService:BindToSimulation()` is only available when this property is `true`.
</Alert>

**Procedural animation** is motion that a script calculates while the game runs, instead of motion that's authored ahead of time in the [Animation Editor](../animation/editor.md).

On a character, procedural animation works as an **offset**. The `Class.Animator` owns the character's pose, and each frame the `Class.Animator` steps, your script adds a small rotation or translation on top of that pose. Because the offset is calculated from live gameplay state, every client calculates it locally for every character it can see.

Use procedural offsets for motion that depends on gameplay values that change every frame. Use keyframed animations for motion you can author in advance, and use [inverse kinematics](../animation/inverse-kinematics.md) when a limb needs to reach a specific point in the world.

## How offsets combine with animations

Each joint in a character rig is an `Class.AnimationConstraint`. Its `Class.AnimationConstraint.Transform|Transform` property holds the joint's current animated pose. Every frame, the engine updates a joint in this order:

1. The `Class.Animator` writes the pose from the playing animations to `Transform`.
2. Callbacks you register with `Class.RunService:BindToSimulation()` run. This is where your script layers its offset onto `Transform`.
3. Physics moves the parts to match the final `Transform` values.

Because the `Class.Animator` writes `Transform` again on the next frame, your offset doesn't build up over time. Your script reapplies it on top of the fresh pose every frame.

<Alert severity="info">
Custom/legacy rigs that still use `Class.Motor6D` joints follow the same rules. Write the offset to `Class.Motor6D.Transform` in the same callback.
</Alert>

## Best practices

These practices keep offsets smooth, in sync with animations, and visible to every player.

### Transform as the only write target

Write offsets only to `Transform`. Don't change `Class.Attachment.CFrame` every frame. The attachments in a rig define the skeleton that animation retargeting uses, so moving them forces the engine to rebuild the rig.

### Animation callback timing

Apply offsets inside the function you pass to `Class.RunService:BindToSimulation()|BindToSimulation()`. It runs after the `Class.Animator` writes the current pose and before physics moves the parts. An offset written in `Class.RunService.RenderStepped|RenderStepped` or `Class.RunService.Heartbeat|Heartbeat` is either overwritten by the next animation update or appears a frame late.

### Throttled frames

To save performance, the engine sometimes skips evaluating an `Class.Animator` on a frame. On those frames, `Class.Animator.EvaluationThrottled|EvaluationThrottled` is `true` and the `Class.Animator` doesn't rewrite `Transform`. If your callback applies the offset anyway, the offset stacks on the previous frame's result and the pose drifts. Skip setting transforms whenever `EvaluationThrottled` is `true`.

### Layered offsets

Multiply your offset onto the animated pose instead of replacing it, so the animation stays visible underneath:

```lua
AnimationConstraint.Transform = proceduralOffset * AnimationConstraint.Transform
```

Keep the offset in a variable in your script. Don't read it back from `Transform`, because the `Class.Animator` overwrites that value on each step.

A rig without an `Class.Animator` has nothing that resets `Transform` between frames. On those rigs, assign the offset directly with `joint.Transform = offset` so it doesn't accumulate.

### Replicated intent

`Transform` doesn't replicate. Instead of replicating the pose, replicate the small input that produces it, such as an aim angle or a look target, and let each client build the pose itself:

- **Player-controlled characters**: The client sends its input through an `Class.UnreliableRemoteEvent`. The server validates the input and stores it as an [attribute](../studio/properties.md#instance-attributes) on the character.
- **Non-player characters**: The server sets the attribute directly.
- **All clients**: Each client reads the attribute in its animation callback. For the local player's own character, read the input directly instead, so there's no round-trip delay.

### Inverse kinematics for goals

For behavior like looking at a point or reaching for an object, use `Class.IKControl` instead of calculating joint angles yourself. Don't add procedural offsets to joints that an `Class.IKControl` drives, because there's no way to apply an offset after the IK solve.

If a character's joint limits stop IK from reaching its goal, set `Class.BallSocketConstraint.LimitsEnabled|LimitsEnabled` to `false` on the joint's `Class.BallSocketConstraint`.
