---
title: Badges
description: Badges are a special award you can gift users when they meet a goal within your game.
---

A **badge** is a special award you can gift players when they meet a goal within your game, such as completing a difficult objective or playing for a certain amount of time. As soon as a player receives a badge, it displays within the **Badges** category of their inventory.

<figure>
<img src="../../assets/publishing/badges/Badges-Inventory.png" width="764" alt="Example badges in a player's inventory" />
<figcaption>Example badges in a player's inventory</figcaption>
</figure>

## Create badges

You can create up to 5 badges for free in a 24‑hour period (GMT) for each game you own. If you want to create more within the 24‑hour period, each additional badge costs 100 Robux.

To create a badge:

1. Navigate to the [Creator Dashboard](https://create.roblox.com/dashboard/creations).
1. Hover over a game's thumbnail, click the **&ctdot;** button, and select **Create Badge**.

   <img src="../../assets/creator-dashboard/Options-Button-Experience-Private.png" width="200" />

1. Optionally, on the create page, click the **Upload Image** button and then select/confirm the image you want to use as the badge's icon. If you don't upload an icon, the badge uses a default badge icon, and you can upload your own icon at any time from the badge's configuration page. Badge creation fees and the free badge quota are the same either way. When creating an image to use for a badge, consider the following:

   - Use a template of **512×512 pixels**.
   - The upload process trims and crops the badge image into a circular icon, so avoid putting important details outside of the circular boundaries.

     <GridContainer numColumns="2">
     <figure>
     <img src="../../assets/publishing/badges/Circular-Trimming-Good.png" width="356" alt="Good circular trimming" />
     <figcaption>
     <Alert severity="success">Main content included</Alert>
     </figcaption>
     </figure>
     <figure>
     <img src="../../assets/publishing/badges/Circular-Trimming-Bad.png" width="356" alt="Bad circular trimming" />
     <figcaption>
     <Alert severity="error">Text content cropped</Alert>
     </figcaption>
     </figure>
     </GridContainer>

1. Complete the following fields:

   - **Name** — A title for the badge.
   - **Description** — A description of what the player can do to earn the badge.
   - **Badge is Enabled** — Whether or not the badge will be enabled when it is created. Disabled badges are not shown under the **Badges** section of the game's main page and cannot be earned by players.

1. Click the **Create Badge** button. The new badge displays within the **Engagement** &rang; **Badges** section on the [Creator Dashboard](https://create.roblox.com/dashboard/creations). If the new badge is enabled, it will also be shown under the **Badges** section of the game's main page.

   <figure>
    <img src="../../assets/publishing/badges/Badge-Experience-Page.png" width="780" />
    <figcaption>Badge on game's main page</figcaption>
    </figure>

## Reorder badges

When a badge is first created, it is placed at the end of the badge list. You can reorder up to 50 badges at once using the drag‑and‑drop interface.

To reorder badges:

1. Navigate to the associated game.
1. In the side panel under the **Engagement** header, navigate to the **Badges** page.
1. Select **Reorder** to navigate to the reordering page.

	 <img src="../../assets/publishing/badges/Reorder-Button.png" width="400" alt="Badge reorder button"/>

1. On the reordering page, drag and drop badges into their preferred order.

	 <img src="../../assets/publishing/badges/Reordering.png" width="780" alt="Badge drag-and-drop to reorder" />

1. Select **Save** to save this order. The specified order should now appear on the game details page.

## Script badges

Common badge scripting workflows include [awarding badges](#award-badges), checking if a player has previously [earned](#check-earned-badges) a badge in your game, and [getting badge information](#get-badge-info).

### Locate badge IDs

A badge's ID is its unique identifier. You'll need this ID when implementing workflows such as [awarding the badge](#award-badges) to a player.

1. On the [Creator Dashboard](https://create.roblox.com/dashboard/creations), navigate to the associated game's **Badges** section under **Engagement**.
2. Hover over a badge's thumbnail, click the **&ctdot;** button, and select **Copy Asset ID** from the context menu.

   <img src="../../assets/creator-dashboard/Options-Button-Badge.png" width="200" />

### Award badges

You can award badges to players throughout your game by calling the `Class.BadgeService:AwardBadgeAsync()` method in a server-side `Class.Script`. `Class.BadgeService:GetBadgeInfoAsync()` returns properties of the badge, including `IsEnabled` which confirms whether or not the badge can be awarded to a player. You can enable or disable a badge from the **Configure Badge** form on the [Creator Dashboard](https://create.roblox.com/dashboard/creations).

The following is an example of a safe function for awarding badges to players.

```lua
local BadgeService = game:GetService("BadgeService")

local function awardBadge(player, badgeId)
	-- Fetch badge information
	local success, badgeInfo = pcall(function()
		return BadgeService:GetBadgeInfoAsync(badgeId)
	end)

	if success then
		-- Confirm that badge can be awarded
		if badgeInfo.IsEnabled then
			-- Award badge
			local awarded, errorMessage = pcall(BadgeService.AwardBadgeAsync, BadgeService, player.UserId, badgeId)
			if not awarded then
				warn("Error while awarding badge:", errorMessage)
			end
		end
	else
		warn("Error while fetching badge info: " .. badgeInfo)
	end
end
```

### Check earned badges

The following script checks when any player enters the game, then uses the `Class.BadgeService:UserHasBadgeAsync()` method to verify if that player owns the badge with the [matching ID](#locate-badge-ids) set in the variable `BADGE_ID`. You can also verify badge ownership in batches of up to 100 badge IDs using the `Class.BadgeService:GetUserBadgesAsync()` method, which returns each owned badge as a dictionary with a `BadgeId` and an `AwardedDate` (a `Datatype.DateTime`) so you can show when a player earned it.

```lua
local BadgeService = game:GetService("BadgeService")
local Players = game:GetService("Players")

local BADGE_ID = 00000000  -- Change this to your badge ID

local function onPlayerAdded(player)
  -- Check if the player has the badge
	local success, hasBadge = pcall(BadgeService.UserHasBadgeAsync, BadgeService, player.UserId, BADGE_ID)

  -- If there's an error, issue a warning and exit the function
	if not success then
		warn("Error while checking if player has badge")
		return
	end

	if hasBadge then
		-- Handle player's badge ownership as needed
	end
end

-- Connect "PlayerAdded" events to the "onPlayerAdded()" function
Players.PlayerAdded:Connect(onPlayerAdded)
```

### Get badge info

To get information about a badge, such as its description or icon asset
ID, call the `Class.BadgeService:GetBadgeInfoAsync()` method with a [badge ID](#locate-badge-ids). For example:

```lua
local BadgeService = game:GetService("BadgeService")

local BADGE_ID = 00000000  -- Change this to your badge ID

-- Fetch badge information
local success, result = pcall(BadgeService.GetBadgeInfoAsync, BadgeService, BADGE_ID)

-- Output the information
if success then
	print("Badge:", result.Name)
	print("Enabled:", result.IsEnabled)
	print("Description:", result.Description)
	print("Icon:", "rbxassetid://" .. result.IconImageId)
	print(string.format("Rarity: %.1f%%, awarded %d times", result.Rarity * 100, result.AwardCount))
else
	warn("Error while fetching badge info:", result)
end
```

The returned dictionary also includes award statistics you can use to show how rare a badge is in your game:

- `AwardCount` — The total number of times the badge has been awarded.
- `PastDayAwardCount` — The number of times the badge was awarded in the past day.
- `Rarity` — A value from 0.0 (0%) to 1.0 (100%) representing the percentage of visitors who earned the badge in the past day, not the percentage of all players who have ever earned it.

These results are cached for a short time, so the statistics aren't real-time.

## Monitor badge requests

The [Badge Service observability](badge-observability.md) dashboard shows the `Class.BadgeService` requests your game makes, broken down by API method, response status, request source, and place. Use it to confirm that badges are awarded as expected and to troubleshoot failed requests.
