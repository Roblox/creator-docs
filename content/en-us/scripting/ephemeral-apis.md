---
title: Ephemeral APIs
description: Ephemeral APIs are temporary engine methods for plugins and AI tools that can change or be removed in any release.
---

An **ephemeral API** is an engine method that Roblox can change or remove in any release, without a deprecation period. Ephemeral APIs give plugins and AI tools access to features that don't have a permanent API yet.

Ephemeral methods aren't listed in the Engine API reference on this site. To find them, use `Class.ReflectionService`, as shown in [Find ephemeral methods](#find-ephemeral-methods). They're also included in the Markdown version of each class page in the Engine API reference, which AI tools can read.

## Who can call them

You can call ephemeral methods from:

- [Plugins](../studio/plugins.md).
- The [command bar](../studio/overview.md#command-bar).
- [Assistant](../assistant/guide.md) and AI tools connected through the [Studio MCP server](../studio/mcp.md).

Scripts in your experience can't call them, so a change to an ephemeral method never breaks a published experience.

Every call to an ephemeral method prints a warning to the [Output](../studio/output.md) window:

```text
PlaceSettings.GetAvatarType is an ephemeral API. It may change or be removed in any release. Don't rely on it beyond this session.
```

## How they differ from other APIs

Most engine APIs are permanent. When Roblox replaces one, it's deprecated but keeps working. Ephemeral APIs don't have this guarantee:

- Their name, parameters, and behavior can change in any release.
- They can be removed in any release, with no deprecation period.
- They're methods only. Properties, events, and callbacks are never ephemeral.

An ephemeral method can still read or write state that's saved with your place. Only the method itself is temporary.

## Find ephemeral methods

`Class.ReflectionService:GetMethodsOfClass()` returns a `ReleaseState` field for each method, set to `"Ephemeral"` for ephemeral methods. The `Context` field describes what the method is for.

```lua
local ReflectionService = game:GetService("ReflectionService")

for _, method in ReflectionService:GetMethodsOfClass("PlaceSettings") do
	if method.ReleaseState == "Ephemeral" then
		print(method.Name, method.Context)
	end
end
```

To leave ephemeral methods out of the results, set `ExcludeEphemeral` in the filter:

```lua
local ReflectionService = game:GetService("ReflectionService")

local stableMethods = ReflectionService:GetMethodsOfClass("PlaceSettings", {
	ExcludeEphemeral = true,
})
```

## Use them safely

Ephemeral methods are best for one-off tasks, such as a command bar script or an AI tool editing your place. For a plugin that you publish or keep using, follow these practices:

- Use a permanent API instead when one exists.
- Check that the method exists before you call it, and have a fallback if it doesn't.
- Expect to update your code when Roblox releases a permanent replacement.

```lua
local ReflectionService = game:GetService("ReflectionService")

local function hasMethod(className: string, methodName: string): boolean
	for _, method in ReflectionService:GetMethodsOfClass(className) do
		if method.Name == methodName then
			return true
		end
	end
	return false
end

if hasMethod("PlaceSettings", "GetAvatarType") then
	-- Call the ephemeral method
else
	-- Fall back to a permanent API, or tell the user the action isn't available
end
```
