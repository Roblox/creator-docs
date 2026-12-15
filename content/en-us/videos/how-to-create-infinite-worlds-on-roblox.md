---
title: How to create infinite worlds on Roblox
description: 'Spoken captions; API names can be wrong. Covers: How games deal with infinity, Create modulescript, Set wrapping behavior, Track your location, Infini-tips.'
date: '2026-12-08'
transcript: true
hideBreadcrumbs: true
related:
  - workspace/streaming/index.md
  - workspace/camera/index.md
---

<iframe width="880" height="495" src="https://www.youtube-nocookie.com/embed/QYpRCc1zBlI" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Spoken captions of [How to create infinite worlds on Roblox](https://www.youtube.com/watch?v=QYpRCc1zBlI), published on the [Roblox Creators YouTube channel](https://www.youtube.com/@RobloxCreators) on December 8, 2026. API names in these captions can be wrong.

Prefer the written documentation: [Instance streaming](../workspace/streaming/index.md), [Customize the camera](../workspace/camera/index.md).

Resources: [roblox.com/games/108317279433472/Glass-Lake-Showcase](https://www.roblox.com/games/108317279433472/Glass-Lake-Showcase), [github.com/Roblox/resources/tree/main/experiences/glass-lake](https://github.com/Roblox/resources/tree/main/experiences/glass-lake).

## How to create infinite worlds on Roblox: Introduction ([0:00](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=0s))

Hello. For many of us, winter time is here, so it's time to touch glass. In this video, I'm going to dive into what it means to design and create an infinite world. We'll go over how big open world games create infinite spaces and how we made our own infinite world in this winter showcase. Let's get into it.

## How to create infinite worlds on Roblox: What is infinity? ([0:15](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=15s))

What is infinity? Everybody loves a good open world or sandbox game where it feels like you can go anywhere and do anything. But even in a digital world, infinity is an illusion. This is actually a problem no matter what platform you're on. One common technical blocker for huge infinite worlds is due to floating point imprecision. If you travel far enough, you would actually start to see objects shimmering and shaking when you stray too far from the world origin, as they struggle to maintain the precise positions and position values get super duper large. While we can't code true infinity, the most important thing is making it feel like infinity to the player ideally in a way that promotes fun gameplay and isn't really boring.

## How to create infinite worlds on Roblox: How games deal with infinity ([0:57](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=57s))

Because of these physical and design limitations, many games take shortcuts when building games with larger realistic worlds. They can hide the edge or force the player back, make the world really big but not infinite, create localized sectors, regions, or separate servers where the player teleports or shifts to once they hit the edge, move the world around the player, or have the player wrap to the other side of the world, which is what we did. In our own glass lake place, you can skate in a direction for hours without ever hitting the border. In reality, the lake is only 8,000-ish studs across, about a mile and change, and you actually wrap back to your starting position after about 5 minutes of sprinting. I chose this specific implementation because I wanted to give a sense of the endless space but still make it reasonably possible to encounter other players or their skating trails.

## How to create infinite worlds on Roblox: How to wrap the world ([1:45](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=105s))

How to wrap the world? Along with shared skating trails, I wanted this infinite world to support fast travel stations, directional indicators to other players, and more. With these game elements in mind, here's how we built this infinite icy lake.

## How to create infinite worlds on Roblox: Create modulescript ([1:58](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=118s))

To start, we'll need to create a shared `Class.ModuleScript`. `Class.ModuleScript|ModuleScripts` are great for reusable code, and we'll need a constant piece of code to handle the world size and the border seams. The lake is made up of 16 tiles, each at the maximum 2048 studs, and each of these tiles are divided into smaller chunks so we can better record coordinate data like skating trails, player locations, and more. The `Class.ModuleScript` does the following: in a wrapping world, there are two ways to get from A to B. The direct line or the short way, is through the scene. Our seam shift function always picks the short way. Our wrap chunk function also assigns each chunk as a non-negative number, which helps us maintain a consistent coordinate assignment. Together, these two functions keep every system honest. Seam shift makes sure every distant goes a short way around, so a station just across the seam is tracked logically and not a mile and a half away, and the wrap chunk gives every chunk a standard assignment value, so every server and client agrees where each trail belongs.

## How to create infinite worlds on Roblox: Set wrapping behavior ([2:54](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=174s))

Now that we know exactly where the edges are and how they seamlessly connect across the world, we need to teleport players exactly 8,192 studs the moment they cross the seam. When you cross, we use pivot to maintain speed and animations so you continue to glide through and not notice the positional shift. As soon as we cross the border, our character is immediately teleported but maintains our animation, momentum, and orientation. In most teleporting games, you may want to use request stream around async to load the landing spot first before teleporting your character. Our experience barely needs it because we built persistent ice ourselves and draw almost everything else per client. After teleporting, you'll notice that our position is completely changed, but animations, orientation, and even the ground is continuous despite teleporting several kilometers every time we cross. Mentioned earlier, each ground tile is a 2048 stud part, and the entire lake is made up of 16 tiles. The server always loads a 3x3 grid of tiles around the player, so there's always ground in every direction, and tiles unload when nobody is near. Near a seam, the server also builds ice from the far side of the world, right where you're about to land, so you'll always arrive on solid ground.

## How to create infinite worlds on Roblox: Set wrapping behavior ([3:59](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=239s))

Trails don't rely on this system. Each assigned chunk stores trails under our consistent wrapping value, so the chunk just past the east edge and the westernmost chunk are not just identical, but the exact same chunk. When you're near the seam, your game already draws trails across the seam on your side. Other skaters work the same way. They're drawn one lap over, so they appear right next to you even though their raw coordinates have them on the far side of the world.

## How to create infinite worlds on Roblox: Track your location ([4:25](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=265s))

So now that we can go in any direction, our repeating world means a character is never more than a half lap from where they started. However, this number also keeps count of how far you've really skated. Every time you cross a seam, it adds a lap in that direction and publishes your subjective non-wrapping coordinates as logical X and logical Z. This lap counts and player coordinate tracking is for your own journey. It's what the world window shows and it sets up the foundation for statistics, badges based on how far you traveled, achievements, quests, unique NPCs you can only find 10 miles out and any more fun stuff you can add. This experience was designed to be small and repeating, so you'll still see the same players, trails, and stations as you repeat through the world. If we wanted to add that extra twist of realism, can you think of a way to hide players and objects unless they're on the same lap as you?

## How to create infinite worlds on Roblox: Infini-tips ([5:12](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=312s))

In this final section, I wanted to call out a few additional takeaways if you're building your own infinite wrapping world. When working with big parts, keep in mind that parts stream by their center. Test streaming with your actual part sizes. Our glass floor tiles are the maximum part size, but if you're standing on the edge of a tile, the center of the next tile is about 1,024 studs away, right at Roblox's default streaming distance. This means the ground might not stream into existence for you to skate on when you cross a seam. This leads us to our next tip: test your edges. I found several bugs in the creation of this experience and the recording of this video right around the seams. For example, for one frame after a wrap, the camera still remembers the old side of the lake, so every trail near you would flicker and reload. Anything that still remembers a position from a moment ago has to know about the scene too, and custom cameras are no exception. It's an endless lake, but the world itself is tiny, the numbers stay small, and every trail has a home shared with everyone you skate with. Hopefully, that gave you of better understanding on one way to make your infinite world.

## How to create infinite worlds on Roblox: Infini-tips ([6:13](https://www.youtube.com/watch?v=QYpRCc1zBlI&t=373s))

Look in the description for links to join the game, open up the experience in Studio, or even clone the Rojo project in our GitHub. And keep an eye out for more content like this in the future. Stay frosty, and I'll catch you next time.
