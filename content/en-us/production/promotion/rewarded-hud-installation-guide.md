---
title: Rewarded HUD installation guide
description: Install the Rewarded Video HUD template, configure its attributes, and set up analytics, A/B testing, and multi-reward support.
hideInPageNavigation: true
---

Thank you for participating in the alpha test of the Rewarded HUD.

This package shows Roblox Rewarded Video ads in-experience through an on-screen HUD button that opens a reward panel. Players who watch a full ad are awarded a developer product, and your existing `Class.MarketplaceService.ProcessReceipt` callback grants the reward.

The HUD runs in **single-reward mode** by default: players receive the product set in `DevProductId`. **Multi-reward mode** is an optional, opt-in feature. When active, players bucketed into the multi-reward experiment receive a product drawn from `MultiRewardList` instead of the default. A valid `DevProductId` is always required, regardless of mode.

The package ships as one `Class.ScreenGui` named `Single_Ad_Reward`. Keep everything inside it together, and drop it into `Class.StarterGui` to get started.

**TL;DR:**

1. Put the `Single_Ad_Reward` `Class.ScreenGui` in `Class.StarterGui`.
2. Set your `DevProductId` and your `PlacementId` on the `Class.ScreenGui` directly.
3. Adjust your settings, such as cooldown and claim limit.

## Install the HUD

1. Copy the `Single_Ad_Reward` `Class.ScreenGui` into **StarterGui**. It must sit directly in `Class.StarterGui`; it doesn't run from anywhere else. Keep its folders (`Shared`, `ServerCode`, `ClientCode`) inside it, and don't move or split them.
2. Create the developer product:
   - Open **Game Settings** > **Monetization** > **Developer Products** > **Create New**, and note the numeric ID.
3. Set the HUD's `DevProductId` and `MultiRewardList` (optional) attributes on the `Class.ScreenGui`. The HUD is single-reward by default, so setting `DevProductId` to your product ID is enough on its own.

   Optionally, set `MultiRewardList` to a comma-separated list of developer product IDs (spaces are fine). Multi-reward doesn't activate from this attribute alone. You must also create the `HUD_Multi_Reward` config key and launch the experiment in Creator Hub. See [A/B testing and multi-reward setup](#ab-testing-and-multi-reward-setup). All three steps are required to activate multi-reward.

   The HUD checks your `DevProductId` with Roblox when the server starts, retrying for about a minute. If the product can't be found, the HUD stays off for that server and prints a warning naming the ID in the server output.

4. Set the remaining attributes. A few additional defaults you can tweak:
   - `PlacementId` = 0 (analytics off; leave at 0 unless you have a Roblox Ads dashboard placement ID to use)
   - `Active` = true (false turns this HUD off)
   - `ClaimLimit` = 3 (max frequency per time period; 0 = no limit)
   - `Cooldown` = 2 (time between successive claims, in **minutes**)
   - `ResetInDays` = 1 (window length in **UTC days**; 1 = daily reset)
   - `UseTopbarPlus` = true (shows the HUD as a TopbarPlus icon when your game runs TopbarPlus; see [TopbarPlus](#topbarplus))

   For example, a claim limit of 3, with a cooldown of 2, and a `ResetInDays` of 1 means a player can get 3 rewards, with a 2-minute wait between rewards, every 1 day.

5. Confirm `Class.MarketplaceService.ProcessReceipt` grants the reward for that `DevProductId`. The Rewarded HUD doesn't replace `Class.MarketplaceService.ProcessReceipt`. The ad triggers the purchase, and your handler grants the reward. You need to do this to make sure ad viewers get the reward.
6. Test and play. The HUD button appears once an ad is loaded. The first check runs 5 seconds after the player joins. If no ad is available, it retries after 30, 90, and 270 seconds. Once shown, the button stays for the session.

   Open the panel to claim. Its button reads **Watch Ad** when an ad is ready, **Unavailable** when one isn't, **Claimed** after a view, and **Next Reward: mm:ss** during the cooldown. A completed view grants the developer product.

   To test saved claims in Studio, open **Game Settings** > **Security**, and enable **Studio Access to API Services**. Without it, claims only last for the current play session.

### Add more HUDs

Each HUD is its own `Class.ScreenGui` in `Class.StarterGui`.

1. Duplicate the `Single_Ad_Reward` `Class.ScreenGui` inside `Class.StarterGui`, then set the new copy's `DevProductId` (and `MultiRewardList`, if used).
2. Restart or replay.

Each copy runs on its own, with its own server, its own connection, and its own rewards. If the buttons keep their default size and position, they line up next to each other automatically. A button you've moved or resized stays where you put it.

HUDs that share the same `DevProductId` and `PlacementId` share a player's saved claim history (claim limit and cooldown). They never share or sync multi-reward selection; each HUD picks a player's product on its own. Use a different `PlacementId` per HUD to keep their limits separate.

## Reference

### Attribute reference

| Attribute         | Type    | Description                                                                                                                   |
| ----------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `DevProductId`    | number  | The developer product that grants the reward. Required. Checked when the server starts; the HUD stays off if it's invalid.    |
| `MultiRewardList` | string  | Optional. A comma-separated list of developer product IDs (spaces allowed). Bucket-B players get one at random per session.   |
| `PlacementId`     | number  | Roblox Ads dashboard placement ID for analytics. 0 means analytics are disabled. Also part of the save key for claim history. |
| `Active`          | boolean | `false` disables this HUD.                                                                                                    |
| `ClaimLimit`      | number  | Max claims per reset window per player. 0 means unlimited.                                                                    |
| `ResetInDays`     | number  | Length of the claim window in days, UTC-aligned. 1 means daily.                                                               |
| `Cooldown`        | number  | Cooldown between successive claims, in minutes. 0 means no cooldown.                                                          |
| `UseTopbarPlus`   | boolean | Shows the HUD as a TopbarPlus icon instead of the on-screen button when TopbarPlus is running. See [TopbarPlus](#topbarplus). |
| `Version`         | string  | Package version label, for reference only. The code doesn't read it.                                                          |

`RuntimeKey` appears on the `Class.ScreenGui` during play. It's generated automatically for each server, so don't set it.

### Where things live

**Single_Ad_Reward** (`Class.ScreenGui`)

**/Shared**

- **Constants**: Shared names, types, and English text for both halves of the package.
- **Strings**: `Class.LocalizationTable` holding the player-facing text.

**/ServerCode**

- **Boot**: Reads the attributes and installs one server copy per HUD.
- **AdServer**: Shows ads; checks eligibility, claim limit, and cooldown.
- **SaveData**: Claim history, stored in the data store `SingleAdRewardHUDData`.
- **RewardSelector**: A/B bucketing and multi-reward selection.
- **Telemetry**: Analytics events.

**/ClientCode**

- **Boot**: Finds this HUD's server and starts the client.
- **AdClient**: Ad availability and the connection to the server.
- **HUDController**: When the button appears, the panel, the claim button, the countdown, and TopbarPlus.
- **ButtonStates**: How the claim button looks in each state.
- **HUDStack**: Lines up default HUD buttons.
- **Localization**: Translates player-facing text.
- **Audio**: SFX (click and complete).

**/RewardsContainer**

- **Reward panel**: Heading, description, product image, claim button, and close button.

**/HUDButton**

- **AdRewardsIconWrapper > Button**: The on-screen HUD button. Keep its `AdPlacementHUDButton` tag, since stacking depends on it.

**Optional modules**

`SaveData`, `Telemetry`, `RewardSelector`, `ButtonStates`, `HUDStack`, `Localization`, `Audio`, and `Shared.Strings` can be removed and the HUD still runs, minus that feature. For example, without `RewardSelector`, every player gets `DevProductId`. `ServerCode.Boot`, `AdServer`, `ClientCode.Boot`, `AdClient`, `HUDController`, and `Shared.Constants` are required.

### Placement ID and analytics

`PlacementId` is important if you want Creator Hub ads reporting for a specific HUD placement. If `PlacementId` is 0, the HUD can still run, but analytics are disabled.

To wire up a `PlacementId`:

1. Go to the Creator Hub for this experience.
2. Open **Ads** > **Placements**, and copy the numeric placement ID.
3. Set the HUD's `PlacementId` attribute to that numeric ID.
4. Use different `PlacementId` values for different HUDs if you want per-placement reporting in Creator Hub.

#### Telemetry reference

| Step                  | Sent by | When                                                                                     |
| --------------------- | ------- | ---------------------------------------------------------------------------------------- |
| `Boot`                | Client  | Once per session, when the HUD first gets an answer about ad availability.               |
| `RegisterOpportunity` | Client  | Once per loaded ad: the panel is open, an ad is loaded, and **Watch Ad** can be pressed. |
| `AdStarted`           | Server  | Right before an ad is shown.                                                             |
| `AdComplete`          | Server  | The player watched the whole ad.                                                         |
| `AdIncomplete`        | Server  | The ad was skipped, interrupted, or failed.                                              |

### A/B testing and multi-reward setup

Multi-reward is controlled per player by a Creator Hub config and experiment. Players in the true bucket get a product from `MultiRewardList` (bucket B); everyone else gets `DevProductId` (bucket A).

To activate the HUD multi-reward feature:

1. Go to the Creator Hub for this experience.
2. On the **Configs** page, click **Create config**. Set **Key name** to `HUD_Multi_Reward`. Set **Type** to boolean. Set **Value** to false. Optionally add a description, then publish when ready.
3. Go to the **Experiments** tab, create an experiment, and set the target metric to **Rewarded Video Earnings** from the dropdown list.
4. Add `HUD_Multi_Reward` to the experiment, set the rollout percentage, and deploy.

Each HUD picks a bucket-B player's product on its own; HUDs never sync their selection. Claim limit and cooldown always count against the main `DevProductId`, even for bucket-B players.

To A/B test the HUD (or switch it off) in Creator Hub:

1. Go to the Creator Hub for this experience.
2. On the **Configs** page, click **Create config**. Set **Key name** to `HUD_Rewards`. Set **Type** to boolean. Set **Value** to true, then publish.
3. To A/B test, go to the **Experiments** tab, create an experiment, select the config from the dropdown list, set the rollout percentage, and deploy. Players who get false never see the HUD.
4. To switch the HUD off, set the value to false and publish. Players see the change the next time they join.

#### Config reference

| Key                | Type    | Description                                                                                                                         |
| ------------------ | ------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `HUD_Rewards`      | boolean | Per player, read when they join. `false` means no HUD for that player; `true` or not found means the HUD is shown.                  |
| `HUD_Multi_Reward` | boolean | Per-player A/B bucket. `true` means bucket B (random from `MultiRewardList`); `false` or not found means bucket A (`DevProductId`). |

### TopbarPlus

If `UseTopbarPlus` is true, your game is running TopbarPlus (any client script has loaded its Icon module), and the HUD button still has its default layout, the HUD appears as a TopbarPlus icon instead of the on-screen button. Otherwise, the regular HUD button is used.

### Debug

Set `DEBUG = true` in `ServerCode.Boot` and `ClientCode.Boot` for verbose `[SingleAdRewardHUD]` prints from the server and the HUD. `RewardSelector` and `Telemetry` have their own `DEBUG = false` at the top.

### FAQ

<BaseAccordion>
<AccordionSummary>
<Typography variant="buttonLarge">Do I need to remove my Rewarded Billboards?</Typography>
</AccordionSummary>
<AccordionDetails>
No. The HUD is a separate system with its own save data, so they can run side by side.
</AccordionDetails>
</BaseAccordion>

<BaseAccordion>
<AccordionSummary>
<Typography variant="buttonLarge">Can the HUD be customized?</Typography>
</AccordionSummary>
<AccordionDetails>
Yes. Restyle the button and panel however you like. If you move or resize the HUD button, it stays where you put it, and it doesn't line up with other HUDs or switch to a TopbarPlus icon.
</AccordionDetails>
</BaseAccordion>

<BaseAccordion>
<AccordionSummary>
<Typography variant="buttonLarge">Can I have more than one HUD?</Typography>
</AccordionSummary>
<AccordionDetails>
Yes. See [Add more HUDs](#add-more-huds).
</AccordionDetails>
</BaseAccordion>

<BaseAccordion>
<AccordionSummary>
<Typography variant="buttonLarge">Why don't I see the HUD button?</Typography>
</AccordionSummary>
<AccordionDetails>
No ad is loaded yet, `Active` is false, the `DevProductId` lookup failed (check the server output), or `HUD_Rewards` is false.
</AccordionDetails>
</BaseAccordion>

<BaseAccordion>
<AccordionSummary>
<Typography variant="buttonLarge">Why don't claims carry over in Studio?</Typography>
</AccordionSummary>
<AccordionDetails>
Turn on Studio Access to API Services (see step 6 of [Install the HUD](#install-the-hud)). Without it, claims only last for the current play session.
</AccordionDetails>
</BaseAccordion>
