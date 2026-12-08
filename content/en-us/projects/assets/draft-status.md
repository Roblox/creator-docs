---
title: Draft status
description: Draft Status lets you upload assets as drafts that only you and your collaborators can use in Studio, then publish them when they're ready for players.
---

<Alert severity="warning">
Draft Status is in **beta**. Functionality and availability might change.
</Alert>

**Draft Status** lets you upload new assets as drafts instead of publishing them immediately. Every asset version has one of two states:

- **Draft** — Loads only in Studio, for you and your Team Create collaborators. Doesn't load for players, including in your own published experiences.
- **Published** — Loads for anyone with permission to use the asset, including players.

Drafts let you iterate on assets without exposing unfinished work, and moderation issues on drafts carry lighter consequences for your account. In most workflows, Roblox [publishes drafts for you](#publish-assets).

Draft Status requires [Asset Privacy](../../projects/assets/privacy.md): privacy controls _who_ can use an asset, and draft status controls _which version_ they get.

<iframe src="https://www.youtube-nocookie.com/embed/-ZlBun6cab0" title="How Asset Drafts work on Roblox" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowFullScreen style={{width: "100%", maxWidth: "880px", height: "auto", aspectRatio: "16 / 9"}}></iframe>

## What Draft Status controls

Draft Status currently supports **Images**, **Meshes**, **MeshParts**, **Decals**, **Models and Packages**, **Audio**, and **Video**. The behavior depends on the upload path:

- **Studio** — With Draft Status enabled, uploading or updating one of the affected asset types from Studio creates a draft version. This includes importing with the 3D Importer or **Import** in Asset Manager, **Save to Roblox**, **Convert to Package**, and uploading a new version of an existing asset.
- **Package updates** — Publishing an update to a Package always publishes the new version immediately, along with any drafts it uses, so the changes reach every place that uses the Package.
- **Creator Dashboard** — Uploads through Creator Dashboard currently publish immediately, regardless of this setting.
- **Open Cloud Assets API** — The [Create Asset](/cloud/reference/features/assets#Assets_CreateAsset) and [Update Asset](/cloud/reference/features/assets#Assets_UpdateAsset) operations publish immediately unless the request sets `"published": false`. See [Upload drafts with the Assets API](#upload-drafts-with-the-assets-api).

Draft status applies to each version of an asset. For example, version 2 of a Model can stay live in your game while your team builds version 3 as a draft.

**Draft Status does not affect:**

- **Distribution eligibility on the Creator Store or Marketplace** — enabling the setting doesn't change your eligibility, but a draft must be published before it can be listed. See [List a never-published asset on the Creator Store](#list-a-never-published-asset-on-the-creator-store).
- **Using your assets in your own published games** — publishing a game publishes the drafts it uses, except those loaded by scripts. See [Publish a game](#publish-a-game).
- **Working with collaborators** — your Team Create collaborators can use your drafts in your experience without publishing them. Sharing an asset directly with another creator, group, or experience publishes it first. See [Collaborate with drafts](#collaborate-with-drafts).

**Key constraints:**

- **Publishing a draft is irreversible.** A published version can't be changed back to a draft.
- **Draft Status requires Asset Privacy.** You must enable Asset Privacy before you can enable Draft Status, and turning Asset Privacy off also turns Draft Status off.
- **Exposing a draft publishes its latest version.** Any action that exposes an asset to another account, such as sharing it or inserting it into someone else's experience, publishes the current draft version, so everyone who uses the asset gets that version. Finish a draft before sharing it.
- **The setting is not retroactive.** Assets uploaded before you enable it stay published. If you turn the setting off, new uploads publish immediately, and existing drafts stay drafts.

## Enable Draft Status

Individual creators and groups can enable Draft Status through Creator Dashboard.

<Tabs>
  <TabItem key = "1" label="As a creator">

To save your new uploads as drafts:

1. Navigate to the [Creator Dashboard](https://create.roblox.com/dashboard/creations).
1. In the top-right corner of the page, click on your username and select **Settings**.
1. In the left-hand navigation, select **Advanced**.
1. Make sure **Asset Privacy** is enabled.
1. In the **Asset Draft Status** section, enable the toggle. New uploads from Studio now save as drafts instead of publishing immediately.

   <img src="../../assets/creator-dashboard/Asset-Draft-Status-Setting.png" alt="The Advanced settings page in Creator Dashboard with the Asset Privacy and Asset Draft Status toggles enabled." width="80%" />

  </TabItem>
  <TabItem key = "2" label="As a group">

<Alert severity="warning">
You can only complete this process if you are the group owner.
</Alert>

To save your group's new uploads as drafts:

1. Navigate to the [Creator Dashboard](https://create.roblox.com/dashboard/creations).
1. In the upper-left, expand the account switcher and select your group.
1. Expand the account switcher again, select **Settings** under the group's name, then select **Group Profile**.
1. Make sure **Asset Privacy** is enabled.
1. In the **Asset Draft Status** section, enable the toggle.

   <img src="../../assets/creator-dashboard/Group-Asset-Draft-Status-Setting.png" alt="The Group Profile settings page in Creator Dashboard with the Asset Privacy and Asset Draft Status toggles enabled." width="80%" />

1. Click **Save Changes**. New uploads your group makes from Studio now save as drafts instead of publishing immediately.

  </TabItem>
</Tabs>

### Upload drafts with the Assets API

To upload a draft through the Open Cloud [Assets API](../../cloud/guides/usage-assets.md), set `"published": false` in a Create Asset or Update Asset request. With Update Asset, the asset's current published version stays live until you publish the new one.

`"published": false` only creates a draft when Draft Status is enabled for the user or group that owns the asset. Otherwise, the upload publishes immediately.

The following example creates a draft Model. To create a group asset, replace `userId` with `groupId`.

```bash title ="Example Request for Create Asset as a Draft"
curl --location 'https://apis.roblox.com/assets/v1/assets' \
--header 'x-api-key: ${ApiKey}' \
--form 'request="{
  \"assetType\": \"Model\",
  \"displayName\": \"Name\",
  \"description\": \"This is a description\",
  \"creationContext\": {
    \"creator\": {
      \"userId\": \"${userId}\"
    }
  },
  \"published\": false
}"' \
--form 'fileContent=@"/filepath/model.fbx";type=model/fbx'
```

To publish an asset you uploaded as a draft through the API, see [Publish assets](#publish-assets).

## See which assets are drafts

Draft assets are marked in a few places:

- **Asset Manager** — Drafts display **Draft** after their version number, such as **Image v1 Draft**. If a draft has an unresolved moderation issue, a warning icon also displays on its thumbnail. If you don't see version numbers, right-click a column header in Asset Manager and turn on the **Version** column.
- **Status filter** — In Asset Manager, filter by **Draft** or **Published** to narrow the asset list to one state, or by **Violation** to find assets with moderation issues.
- **Development Items** — On the Creator Dashboard [Development Items](https://create.roblox.com/dashboard/creations) page, drafts display a **Draft** label next to their version number.

<img src="../../assets/studio/asset-manager/Draft-Labels-Grid-View.png" alt="Asset Manager in grid view, with Draft after the version number of draft assets and warning icons on drafts with moderation issues." width="80%" />

## Publish assets

You don't usually need to publish manually. Roblox automatically publishes an asset's latest version when you:

- Share the asset directly with another creator, group, or experience, from its **Permissions** page in Creator Dashboard or with **Share** in Asset Manager.
- Set the asset to Open Use.
- Insert the asset into an experience owned by a different account than the one that owns the asset, from the Toolbox or with **Add to experience** in Asset Manager, or paste its ID into a property in that experience.
- Publish something that uses the asset, such as an experience or another asset that depends on it.
- Upload an avatar item that uses the asset to the Marketplace from Studio.

If moderation rejected the asset's latest version, sharing it and setting it to Open Use are blocked. Upload a new version to fix it.

### Publish from Asset Manager

To manually publish drafts from Asset Manager:

1. Open [Asset Manager](../../projects/assets/manager.md) in Studio.
1. To show only drafts, open the filter menu and, under **Status**, select **Draft**.

   <img src="../../assets/studio/asset-manager/Status-Filter-Draft.png" alt="The Asset Manager filter menu with Draft selected under Status." width="80%" />

1. Select up to 100 draft assets you want to publish.
1. Right-click the selection and choose **Publish**.

If moderation rejected any selected draft, nothing is published, and a dialog lists the assets with issues. Remove them from the selection and try again.

### List a never-published asset on the Creator Store

An asset that has never been published can't be distributed on the Creator Store until you publish it.

To publish and list a never-published asset:

1. Navigate to the asset's **Configure** page in Creator Dashboard.
1. In the **Distribution** section, click **Publish** in the **Not distributed on Creator Store** alert.

   <img src="../../assets/creator-dashboard/Not-Distributed-Publish-Alert.png" alt="The Distribution section of an asset's Configure page, with a Not distributed on Creator Store alert and a Publish button above the Distribute on Creator Store toggle." width="60%" />

1. Enable **Distribute on Creator Store** and continue listing the asset as usual.

If the asset already has a published version, the Creator Store keeps showing that version until you publish the newer draft.

### Publish a game

When you publish a place in Studio, Studio automatically publishes most of the draft assets the place uses.

Studio doesn't publish:

- Assets you don't have permission to publish.
- Assets still under moderation review, or assets that moderation rejected.
- Assets that a script loads by ID at runtime, such as with `Class.InsertService:LoadAsset()`, or IDs that a script assigns to a property like `Class.Decal.Texture` or `Class.Sound.SoundId`.

These assets don't load for players until they're published. Assets still under review aren't published automatically later, so publish the game or the assets again after review completes. Before you publish the game, manually publish any assets that scripts load at runtime from [Asset Manager](#publish-from-asset-manager).

Studio also checks the place for other issues, such as assets that don't exist, and lets you know if it finds any.

<img src="../../assets/studio/general/Fix-Asset-Issues-Dialog.png" alt="A Studio dialog listing an Image asset that the game won't load because of a moderation violation." width="80%" />

## Collaborate with drafts

Your [Team Create](../../projects/collaboration.md) collaborators can use your drafts in Studio, the same as your published assets.

This only applies within experiences owned by the same account that owns the draft. Only the owning account can publish a draft:

- If you insert your own draft into an experience owned by a different account, Roblox publishes it.
- If a collaborator tries to use your draft in an experience owned by a different account, such as their own account or a different group, they get a generic "no access" error until you publish it. This includes collaborators who can publish the game.

A user-owned asset used in a group-owned experience, or the reverse, also counts as a different account.

## Moderation

Draft assets still go through moderation review and must pass it before they can publish.

If moderation finds an issue with a draft:

- **Less severe issues** — The draft stays available to you and your collaborators in Studio with a warning so you can fix it, and the consequences are lighter than for a published asset. If you repeatedly upload violating content in a short period, your account faces the same consequences as it would for published assets.
- **Serious violations** — The draft is blocked, and the same consequences apply as for a published asset.

To find drafts with warnings, open the Asset Manager filter menu and, under **Status**, select **Violation**. Warnings are currently generic. To see the details of a warning, insert the asset or check the [appeals portal](https://www.roblox.com/report-appeals#/). Then upload a fixed asset or version, or appeal if you think the review was wrong.
