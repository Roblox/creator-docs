---
title: Private servers
description: Private servers are a subscription-based feature that allows players to decide who can play a game with them.
---

A **private server** is a subscription-based feature that allows a player to decide who can play a game with them. While private servers can be free, you can also use private servers as a method of monetization by charging players who want to access private servers a **monthly Robux fee**.

<Alert severity="info">
[Roblox Plus](../monetization/roblox-plus.md) subscribers get access to paid private servers at no cost. You still earn up to 100 Robux per subscriber each month based on the time they spend in your paid private servers. See [Earn from paid private server time](../monetization/roblox-plus.md#earn-from-paid-private-server-time) for details.
</Alert>

Private servers offer players privacy in circumstances like:

- Playing games with friends.
- Holding gatherings such as classes, meetings, or parties.
- Recording and/or streaming without other players.
- Gathering in-game resources.

<Alert severity="warning">
You cannot enable [paid access in Robux](../monetization/paid-access-robux.md) or [paid access in local currency](../monetization/paid-access-local-currency.md) and private servers at the same time.
</Alert>

<Alert severity="info">
Players under the age of 13 may not be able to join private servers depending on their privacy and parental control settings.
</Alert>

## Enable private servers

Before you can enable private servers, your game must be [public](../../production/publishing/publish-games-and-places.md#release-games).

To create a private server:

1. Navigate to the game's main page on the [Creator Dashboard](https://create.roblox.com/dashboard/creations).
1. In the left-hand navigation, expand **Audience** and then click **Advanced Settings**.
1. In the **Private Servers** section, toggle on **Allow private servers**. Additional settings appear for setting how to monetize private servers:

   - Enable **Requires Robux** and enter the amount of Robux you want players to pay to access private servers. The price you enter affects the amount of Robux you earn per sale.
   - Disable **Requires Robux** to make private servers free to all.

1. Click the **Save Changes** button.

<Alert severity="info">
[Roblox Plus](../monetization/roblox-plus.md) subscribers get access to paid private servers at no cost. You still earn up to 100 Robux per subscriber each month based on the time they spend in your paid private servers. See [Earn from paid private server time](../monetization/roblox-plus.md#earn-from-paid-private-server-time) for details.
</Alert>

<Alert severity="warning">
Changing the price of private servers **cancels all active subscriptions**. Players who had active subscriptions automatically receive a private message in their inbox about this change.
</Alert>

## Prompt players to set up a private server in-game

Players often want a private server while they're already playing, such as when they want to join friends or get their own space. `Class.MarketplaceService:PromptVIPServerPurchase()` lets you prompt a player to set up and join a private server without leaving your game. You decide when to show the prompt, such as from a button in a lobby or after a round ends.

To add the prompt to your game:

1. [Enable private servers](#enable-private-servers) for your game.
1. Add a button or other trigger in your game.
1. From a `LocalScript` or `Script`, call `Class.MarketplaceService:PromptVIPServerPurchase()` and pass in the target player.

The following example calls the prompt from a `LocalScript` when a player clicks a button:

```lua title="Client"
local MarketplaceService = game:GetService("MarketplaceService")
local Players = game:GetService("Players")

local localPlayer = Players.LocalPlayer
local buyButton = script.Parent.BuyPrivateServerButton

buyButton.Activated:Connect(function()
	local success, errorMessage = pcall(function()
		MarketplaceService:PromptVIPServerPurchase(localPlayer)
	end)

	if not success then
		warn("Failed to open private server purchase prompt:", errorMessage)
	end
end)
```

The prompt uses the price from your private server settings. It only lets players create a new private server; it doesn't let a player join a private server they already own for your game. Players must still access existing private servers from outside the game.

Every existing way of joining a private server still works alongside the prompt. To check whether a player is on a private server, use `Class.DataModel.PrivateServerId|game.PrivateServerId` and `Class.DataModel.PrivateServerOwnerId|game.PrivateServerOwnerId`.

<Alert severity="info">
Players invited to a private server don't get a notification yet. Until that's available, friends can join from the server owner's profile.
</Alert>
