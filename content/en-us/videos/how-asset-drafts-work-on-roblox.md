---
title: How Asset Drafts work on Roblox
description: 'Spoken captions; API names can be wrong. Learn how asset drafts work on Roblox to increase your productivity and flexibility when managing assets for your game. Covers: Enabling in Creator Hub, Studio demonstration.'
date: '2026-12-08'
transcript: true
hideBreadcrumbs: true
---

<iframe width="880" height="495" src="https://www.youtube-nocookie.com/embed/-ZlBun6cab0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Spoken captions of [How Asset Drafts work on Roblox](https://www.youtube.com/watch?v=-ZlBun6cab0), published on the [Roblox Creators YouTube channel](https://www.youtube.com/@RobloxCreators) on December 8, 2026. API names in these captions can be wrong.

## How Asset Drafts work on Roblox: Introduction ([0:00](https://www.youtube.com/watch?v=-ZlBun6cab0&t=0s))

Hey, I'm ThirteenDucks, a software engineer at Roblox, and in this video, I'm going to be showing you all about draft assets. Draft status is a new foundational concept for assets to allow you to keep creating with fewer interruptions. When assets are created as drafts, you get feedback on potential violations without facing consequences, so minor infractions don't stop your entire workflow. In part one, we'll go over how to enable draft status in Creator Hub, and in part two, we'll cover various workflows using draft status in Studio.

## How Asset Drafts work on Roblox: Enabling in Creator Hub ([0:28](https://www.youtube.com/watch?v=-ZlBun6cab0&t=28s))

To enable asset draft status, you can do so via Creator Hub settings. To do so for a user account, navigate to the **Settings** page > **Advanced**, and you'll see a toggle for asset draft status. Setting this to be true will start newly uploaded assets from Studio to be created as drafts. Note that this requires asset privacy to be enabled for the account. Similarly, for groups, head to the group settings, scroll down, and you'll see the same toggle enabling newly created assets to be created as drafts.

## How Asset Drafts work on Roblox: Studio demonstration ([1:00](https://www.youtube.com/watch?v=-ZlBun6cab0&t=60s))

Over in Studio, I have my scene with two banners of pictures of bears. I've decided that I want to replace these pictures of bears with pictures of wolves, and I want it to reflect that something happened here. To start, I'm going to import one of my banners, import it from Asset Manager. After enabling the beta, when you right-click on this hotbar, you can enable the version and you can see that the version shows up as v1 draft. This image was created in the draft state, so let's change it over to this ID. And this looks pretty good, but what if we wanted to be a little bit more blood in this photo? I have a second image prepared here, and I'm going to import it as well. I'm waiting for moderation to complete before I can see the image.

## How Asset Drafts work on Roblox: Studio demonstration ([2:03](https://www.youtube.com/watch?v=-ZlBun6cab0&t=123s))

And now, once this image has been uploaded, we can see that it was marked as violative, but we can actually use it in Studio. Now we can see that one of them has this more severe graphic, while one of them has a less severe graphic. Both of these are draft images, so what happens if I try to publish the place? You'll see a toast down here that it's processing, and once it's complete, we'll see that this asset has an issue. We can see that the second image I uploaded was marked as having a violation and thus cannot be published. You can click **Copy table** to get this list. Back in Asset Manager, we can see that the V1, the original, was successfully published as it did not have a violation. The V2, since it had the violation, could not be published and would not show up in a live game. So over in Assistant, let's ask it.

## How Asset Drafts work on Roblox: Studio demonstration ([3:05](https://www.youtube.com/watch?v=-ZlBun6cab0&t=185s))

"Hey, can you help me find these assets?" While we're at it, we can try showcasing some of the other issues that the place published dialogue will show. Say, for example, that in this banner I typed in an asset that did not exist. Well, what happens if I try to publish it? We can now see there are two assets with issues, and both of them are as we expect. So Assistant just got back to me. Let's say that I will provide an image asset ID, and let's give it the other image asset ID. We'll give it that asset ID for the one that was non-violative, and it was able to update it. We can go ahead and try to publish again, and this time, there were no errors to be seen. Couple of other ways that assets can be published: over here, we have my original bear banner that was a draft image.

## How Asset Drafts work on Roblox: Studio demonstration ([4:11](https://www.youtube.com/watch?v=-ZlBun6cab0&t=251s))

Over in Asset Manager, we can right-click and click **Publish**. It is now going to be visible to all. Another way assets can be made published is when they are shared, so in this case, I'm going to import my bear banner one more time. We'll see a pop-up over here and we can share it with collaborators; let's share it with a friend of mine. We can click **Share**, and not only has the asset been shared with them, but you can see that it is no longer a draft asset. Additionally, when inserting an asset across accounts, in this case, I'm going to create it under my group. It will show up in my group inventory as a draft asset. However, if I were to try to drag this into my place, we can see that it was in fact published. Additionally, publishing an asset to Creator Store will also publish the latest version.
