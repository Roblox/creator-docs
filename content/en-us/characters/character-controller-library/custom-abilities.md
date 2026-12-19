---
title: Custom abilities
description: Custom abilities in the Character Controller Library (CCL) evaluate what a character can do, as well as enable flexible behavior composition such as a character being able to move while also aiming and crouching.
---

import BetaAlert from '../../includes/beta-features/beta-alert.md'
import Enable from '../../includes/studio/character-controller.md'
import ActionSlots from '../../includes/action-slots.md'

This guide outlines how to add a custom **dash** ability for all player characters via the [Character Controller Library](./index.md), where activating the ability speeds the character forward in the direction it's facing, followed by a short cooldown before players can dash again.

<BetaAlert betaName="AvatarAbilities Character Controller Library" leadIn="The CCL is currently in beta. Enable it through " leadOut=" and then enable it as described in the following section." components={props.components} />

## Enable CCL

<Enable components={props.components} />

## Ability module

The first step in authoring a custom ability is to create an `AbilityDefinition` inside a `Class.ModuleScript` that can be shared between the server and client.

1.  Create a `Class.ModuleScript` inside `Class.ReplicatedStorage`/`CustomAbilities` (a `Class.Folder`).
2.  Rename it to `Dash` as a unique identity.

    <img src="../../assets/studio/explorer/ReplicatedStorage-CustomAbilities-Dash.png" width="320" />

3.  Paste the following supporting code into the new `Dash` script:

        ```lua
        local AvatarAbilities = require("@rbx/AvatarAbilities")

        local Identifiers = AvatarAbilities.Identifiers
        local Rule = AvatarAbilities.Rule
        local Sensor = Identifiers.Sensor
        local All, Any, Not = Rule.All, Rule.Any, Rule.Not
        ```

## Ability definition

The core behavior of any ability is defined through its `AbilityDefinition` (line `8`+), a Luau table that defines its identity, conditions, behavior, and lifecycle.

```lua title="ModuleScript (Dash)"
local AvatarAbilities = require("@rbx/AvatarAbilities")

local Identifiers = AvatarAbilities.Identifiers
local Rule = AvatarAbilities.Rule
local Sensor = Identifiers.Sensor
local All, Any, Not = Rule.All, Rule.Any, Rule.Not

local Dash: AvatarAbilities.AbilityDefinition = {
	Name = "Dash",
	Labels = { "Dashing" },
	StartsWhen = All( Sensor.Ground, Not("DashCooldown") ),
	RunsWhile = "DashWindow",
	Input = {
		InputName = "Dash",
		Mode = "Press",
		ActionSlot = 5
	},
	TimedLabels = {
		OnStart = { DashWindow = 0.2 }, -- Seconds the dash stays "active"
		OnStop = { DashCooldown = 1.0 }, -- Seconds until characters can dash again
	},
}

function Dash.OnStart(managerCtx: AvatarAbilities.ManagerContext, abilityCtx: AvatarAbilities.AbilityContext)
	local rootPart = managerCtx.AbilityOwner.PrimaryPart
	if rootPart then
		rootPart:ApplyImpulse(managerCtx.RootLookVector * 80 * rootPart.AssemblyMass)
	end
end

return Dash
```

The following table outlines every parameter in the dash ability's `AbilityDefinition` table:

<table>
<thead>
	<tr>
		<th>Field</th>
		<th>Description</th>
	</tr>
</thead>
<tbody>
	<tr>
		<td>`Name`</td>
		<td>The ability's unique identity; other abilities can reference it in conditions and conflicts. Registering two abilities with the same `Name` throws an error. For a few similar abilities, give each a different `Name` and share a common [label](./index.md#labels) in `Labels`. The `Class.ModuleScript` name, not this field, determines the unique `Class.Configuration` key under the character.</td>
	</tr>
	<tr>
		<td>`Labels`</td>
		<td>A [label](./index.md#labels) is a named bit in a shared world mask which acts as the coordination bus between abilities. Essentially, an active ability broadcasts its `Labels` to the world mask, while ability [conditions](./index.md#conditions) (`StartsWhen` or `RunsWhile`) test the world mask and react. Abilities never call each other; they merely broadcast labels and react to labels.</td>
	</tr>
	<tr>
<td>`StartsWhen`</td>
<td>
One or more [conditions](./index.md#conditions) which are checked every frame while the ability is **inactive**; when they're all `true`, the ability can start. The notation `All()` means that **all** of the nested conditions must be `true`, specifically:

- `Sensor.Ground` — The character is standing on the ground (no air-dashing).
- `Not("DashCooldown")` — The `DashCooldown` label is absent (`Not()` takes exactly one label, not a group).

</td>
	</tr>
	<tr>
		<td>`RunsWhile`</td>
		<td>One or more [conditions](./index.md#conditions) which are checked every frame while the ability is **active**; the moment they stop being `true`, the ability stops. The sole condition <Typography noWrap>`RunsWhile = "DashWindow"`</Typography> means the ability keeps running while the `DashWindow` label exists. `RunsWhile` holds world conditions only and input never enters it, so this field exists purely to time out the dash window on its own. See [inputs](./index.md#inputs) for how `Input.Mode` (not `RunsWhile`) controls when a `Hold` or `Toggle` ability stops from its input.</td>
	</tr>
	<tr>
<td>`Input`</td>
<td>
The [input](./index.md#inputs) which triggers the ability. The CCL always adds it to `StartsWhen`.

- `InputName = "Dash"` specifies the input the ability listens to.
- `Mode = "Press"` tells the ability to activate when the input is pressed.
- `ActionSlot` defines the input's [action slot](#input-definition).

</td>
	</tr>
	<tr>
		<td>`TimedLabels`</td>
		<td>Timed labels appear for a fixed number of seconds and expire on their own, independent of whether the ability is still running. `OnStart`/`OnStop` broadcast their [labels](./index.md#labels) when the ability starts/stops, respectively. When the associated duration ends, the label(s) expire.</td>
	</tr>
</tbody>
</table>

Collectively, `StartsWhen`, `RunsWhile`, and `TimedLabels` form the dash ability's entire loop:

1. `StartsWhen = All( Sensor.Ground, Not("DashCooldown") )` — Assuming the character is on the ground and not in a dash cooldown period, `TimedLabels.OnStart` broadcasts the `DashWindow` label for `0.2` seconds.
2. `RunsWhile = "DashWindow"` keeps the dash running.
3. After `0.2` seconds, the `DashWindow` label expires, so <Typography noWrap>`RunsWhile = "DashWindow"`</Typography> becomes `false` and the ability stops (no need to include an `OnStop` [callback](./index.md#callbacks) function).
4. `TimedLabels.OnStop` broadcasts the `DashCooldown` label for `1.0` seconds, and because `StartsWhen` contains a `Not("DashCooldown")` condition, players cannot dash again during this cooldown.
5. Once the `DashCooldown` label expires, everything resets automatically and players can attempt another dash.

Following the `AbilityDefinition` table, the `OnStart` [callback](./index.md#callbacks) function runs **once** at the moment the ability activates. This is where the actual dash happens. The function's first parameter, `managerCtx`, is a `ManagerContext` object with multiple properties, including:

- `managerCtx.AbilityOwner` — The character `Class.Model`, such that `managerCtx.AbilityOwner.PrimaryPart` is the root part.
- `managerCtx.RootLookVector` — The direction the character is facing.

Dash only needs this one callback, as the impulse is applied in a single instant and the timed labels handle the rest. See [callbacks](./index.md#callbacks) for info on `OnUpdate`, `OnStop`, `OnSetup`, and `OnTeardown`.

## Ability registration

Registration of custom abilities for each player character must occur on the server:

1. Place a new `Class.Script` inside `Class.ServerScriptService`.
2. Rename it to `RegisterCustomAbilities` (this script can be used to register multiple abilities in a loop).
3. Paste the following code into the script. Note that abilities are added per-character by passing the [ability module](#ability-module) as the first argument to `AddAbility()` on the character's `AbilityManager`, obtained through `AvatarAbilities.waitForAbilityManager()`.

```lua title="Script in ServerScriptService"
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local AvatarAbilities = require("@rbx/AvatarAbilities")

local CUSTOM_ABILITIES = {
	ReplicatedStorage.CustomAbilities.Dash,
	-- ...
}

local function onCharacterAdded(character: Model)
	local abilityManager = AvatarAbilities.waitForAbilityManager(character, 10)
	if not abilityManager then return end

	for _, abilityModule in CUSTOM_ABILITIES do
		abilityManager:AddAbility(abilityModule)
	end
end

local function onPlayerAdded(player: Player)
	player.CharacterAdded:Connect(onCharacterAdded)
	if player.Character then task.spawn(onCharacterAdded, player.Character) end
end
Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in Players:GetPlayers() do
	onPlayerAdded(player)
end
```

<Alert severity="info">
`AvatarAbilities.addAbilityForCharacter()` and `removeAbilityForCharacter()` are deprecated. Instead, get the character's `AbilityManager` with `getAbilityManager()` or `waitForAbilityManager()`, then call its `AddAbility()` or `RemoveAbility()` methods.
</Alert>

Although registration occurs on the server, ability callbacks run in both the predicted client simulation and the authoritative server simulation. Keep callback behavior deterministic so both simulations produce the same result.

## Extend built-in abilities

To customize a built-in ability, or any other ability definition, call `AvatarAbilities.extendAbility(entry, overrides)`. It returns a modified **copy** of the ability and never changes the original. The `entry` can be a built-in ability's name, such as `Identifiers.Ability.Jumping`, an ability `Class.ModuleScript`, or an ability definition table.

The `overrides` table uses the same fields as an ability definition, all optional. How each field combines with the base ability depends on its type:

<table>
<thead>
  <tr>
    <th>Field Type</th>
    <th>Behavior</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Settings tables such as `Configuration`, `State`, `Input`, `ExclusiveGroup`, and `TimedLabels`</td>
    <td>Merge key by key. Name only the keys you want to change.</td>
  </tr>
  <tr>
    <td>Lists such as `Labels`, `Blocks`, `Stops`, and `Suspends`</td>
    <td>Replace the base list. Include `Rule.Super` in the list to keep the base list's items at that position.</td>
  </tr>
  <tr>
    <td>Conditions (`StartsWhen`, `RunsWhile`)</td>
    <td>Replace the base condition. Use `Rule.Super` inside the new condition to include the base condition, for example `All(Super, "Extra")`.</td>
  </tr>
  <tr>
    <td>Lifecycle callbacks such as `OnStart`</td>
    <td>Replace the base callback. Your callback receives the base callback as an extra last argument, `super`. The base behavior runs only if you call `super`.</td>
  </tr>
</tbody>
</table>

For example, the following override makes the built-in **Jumping** ability jump higher, and blocks it while the custom dash ability's `Dashing` label is present, in addition to its existing blocks:

```lua
local AvatarAbilities = require("@rbx/AvatarAbilities")

local Ability = AvatarAbilities.Identifiers.Ability
local Super = AvatarAbilities.Rule.Super

local HighJumping = AvatarAbilities.extendAbility(Ability.Jumping, {
	Blocks = { Super, "Dashing" },
	Configuration = { JumpHeight = 12 },
})
```

## Ability presets

`AvatarAbilities.Presets` contains ready-made ability lists for common character setups:

<table>
<thead>
  <tr>
    <th>Preset</th>
    <th>Abilities</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>`Presets.Abilities.Default`</td>
    <td>All built-in abilities.</td>
  </tr>
  <tr>
    <td>`Presets.Abilities.HumanoidParity`</td>
    <td>The abilities that match legacy `Class.Humanoid` behavior: every built-in ability except **Crouching**, **Sprinting**, and the abilities for grabbing, holding, and throwing objects.</td>
  </tr>
  <tr>
    <td>`Presets.Abilities.None`</td>
    <td>No abilities, so the character is an inert rigid body.</td>
  </tr>
</tbody>
</table>

`Presets.Default`, `Presets.HumanoidParity`, and `Presets.Bare` are full character configurations built from these lists.

To set the abilities that every character starts with, add a `Class.ModuleScript` named `AbilityManagerCharacterConfig` to `Class.ReplicatedStorage`. It returns a character configuration whose `Abilities` list can mix built-in ability names, ability modules, and definition tables such as the output of `extendAbility()`. The following module starts from the legacy humanoid preset and swaps **Jumping** for the extended version above:

```lua title="ModuleScript (AbilityManagerCharacterConfig) in ReplicatedStorage"
local AvatarAbilities = require("@rbx/AvatarAbilities")

local Ability = AvatarAbilities.Identifiers.Ability
local Presets = AvatarAbilities.Presets
local Super = AvatarAbilities.Rule.Super

local HighJumping = AvatarAbilities.extendAbility(Ability.Jumping, {
	Blocks = { Super, "Dashing" },
	Configuration = { JumpHeight = 12 },
})

local abilities = {}
for _, ability in Presets.Abilities.HumanoidParity do
	table.insert(abilities, if ability == Ability.Jumping then HighJumping else ability)
end

return {
	Abilities = abilities,
}
```

The module lives in `Class.ReplicatedStorage`, not in the character, so the server and every client read the same configuration.

## Input definition

As noted in [ability definition](#ability-definition), the `Input` definition specifies how the ability is activated. Its `ActionSlot` field defines an **action slot** which is associated with a list of `Class.InputAction|InputActions` and `Class.InputBinding|InputBindings`.

The CCL always `AND`s the generated input trigger into `StartsWhen`, and `Input.Mode` (not `RunsWhile`) controls how a `Hold` or `Toggle` ability starts and stops from that input. `RunsWhile` holds world conditions only; putting the input itself into `RunsWhile` throws an error. To make a `Hold` or `Toggle` ability outlast its input under a world condition, use `Input.OutlivesInputWhile` instead. For details and an example, see [inputs](./index.md#inputs).

<ActionSlots components={props.components} />

Use the following inputs to open, scroll through, and activate slots in the overflow menu:

<table size="small">
<thead>
  <tr>
    <th></th>
    <th>Keyboard & Mouse</th>
    <th>Gamepad</th>
    <th>Touch</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Entry</td>
    <td>`Enum.KeyCode.M|M`</td>
    <td>`Enum.KeyCode.DPadUp|DPadUp`</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Exit</td>
    <td>`Enum.KeyCode.M|M`</td>
    <td>`Enum.KeyCode.ButtonB|ButtonB`</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Scroll through</td>
    <td>`Enum.KeyCode.MouseLeftButton|MouseLeftButton` arrows UI</td>
    <td>`Enum.KeyCode.ButtonL1|ButtonL1`/`Enum.KeyCode.ButtonR1|ButtonR1`</td>
    <td>
      <ul>
        <li>Tap arrows UI</li>
        <li>Scroll with finger</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Activate</td>
    <td>`Enum.KeyCode.MouseLeftButton|MouseLeftButton`</td>
    <td>`Enum.KeyCode.ButtonA|ButtonA`</td>
    <td>Tap</td>
  </tr>
</tbody>
</table>
