---
title: How to make a 2.5D game on Roblox
description: 'Spoken captions; API names can be wrong. Learn how to make a 2.5D game on Roblox using billboards, three.js porting, AnimatedImage, lit quads, and more through an AI accelerated workflow. Covers: Getting started, Creating and importing, 2D vs 2.5D, Creating the environment, Lighting 2D characters.'
date: '2026-12-02'
transcript: true
hideBreadcrumbs: true
---

<iframe width="880" height="495" src="https://www.youtube-nocookie.com/embed/FsLTH64iWPw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>

Spoken captions of [How to make a 2.5D game on Roblox](https://www.youtube.com/watch?v=FsLTH64iWPw), published on the [Roblox Creators YouTube channel](https://www.youtube.com/@RobloxCreators) on December 2, 2026. API names in these captions can be wrong.

Resources: [roblox.com/games/121782308419693/2-5D-Demo](https://www.roblox.com/games/121782308419693/2-5D-Demo).

## How to make a 2.5D game on Roblox: Introduction ([0:00](https://www.youtube.com/watch?v=FsLTH64iWPw&t=0s))

If you google "What is a 2.5D game?", you get a 2.5D game is a video game that blends elements of 2D and 3D design, and a picture of Octopath Traveler. And if you google "How to make a 2.5D game on Roblox", you get told to use Roblox's AI Build feature or by building in Roblox Studio with the locked side-view camera and constrained movement in Roblox's 3D world. Overall, not super helpful, so this video exists to cover that gap. Hey, I'm Josh, and in this video, I'm going to show you how I made this 2.5D vertical slice on Roblox, from the characters to the environment and even a VFX and battle sequence.

2.5D means 2D characters standing in a 3D world seen through one fixed camera and lit by the same light so everything looks like it goes well together. The primary point of this video is to show you how fast you can go from seeing the things in your head to seeing them in Studio with the power of AI. Yes, I know, I know, I hear you. This video is going to have a lot of AI in it. You can click off now or stay with me. There's still good stuff to know here that can help you make the things you see in your head even if you're not using AI, but yes, it is going to be an AI forward video.

## How to make a 2.5D game on Roblox: Introduction ([1:07](https://www.youtube.com/watch?v=FsLTH64iWPw&t=67s))

The place file is available in the description for you to study, yoink out what you need for your own projects, and generally just build on top of. The intent here is for you to take it and run with it.

## How to make a 2.5D game on Roblox: Getting started ([1:16](https://www.youtube.com/watch?v=FsLTH64iWPw&t=76s))

All right, so getting started, you're going to need to connect your agent to Studio. There's a video here that explains how to get that hooked up. I recommend using Claude for Opus 5.5 with OpenAI image gen API access or doing it all with ChatGPT and Astra. As models get better and those recommendations become outdated, the real requirement here is just to use a model with great image generation since that's where we're going to be getting all of our characters, animations, textures, and effects. Secondly, after that, you're going to want to get the software Aseprite because when it comes to pixel art, it really can't be beat.

## How to make a 2.5D game on Roblox: Creating and importing ([1:44](https://www.youtube.com/watch?v=FsLTH64iWPw&t=104s))

And Aseprite ties directly to our first step, which is creating and importing 2D sprites. For those of you not using AI and still watching this video, of which there's like probably four of you, this is the part where you make your character, your idle, walk, run in four facings, tag each one, set each frame's duration, make it look just the way you want in Aseprite. Then you just import the Aseprite file through the Asset Manager. Roblox turns it into an `Enum.AnimatedImage`, a new asset type that carries every frame, tag, and timing in one asset ID.

When you double click it in the Asset Manager, it puts it as an `Class.ImageLabel` under a `Class.ScreenGui` with the new `Class.AnimationPlayer` instance pointed at it. Then just tell it which clip to play, and congrats, you now have your 2D sprites in Roblox. If you're using AI, the workflow is the same, only you'd start by generating the concept of your characters, then turn that into a sprite sheet with your idle, walk, run, and four facings, and open that in Aseprite, clean it up if you want, tag it, and then import that into Studio. The big thing to know here about this flow is that `Enum.AnimatedImage` and `Class.AnimationPlayer`, regardless of if you're using AI or not, is that it makes it so that the timing lives in the asset. As time goes on, `Enum.AnimatedImage` and `Class.AnimationPlayer` will extend this convenience and design philosophy beyond just Aseprite.

## How to make a 2.5D game on Roblox: 2D vs 2.5D ([2:52](https://www.youtube.com/watch?v=FsLTH64iWPw&t=172s))

Okay, great. Now that you have your 2D animation in Roblox, you'll notice that `Enum.AnimatedImage` got dropped in a `Class.ScreenGui`, which is pure 2D as you can see by the animation playing while the world moves behind it. To get your 2D character into the third dimension, you'll want to use a `Class.BillboardGui` instead and attach it to the character's `HumanoidRootPart` offset so that the feet touch the ground. This way, the billboard always faces the camera and accesses the character with the invisible character underneath doing the walking, jumping, and colliding.

The main reason for doing this is that one, it wouldn't be 2.5D without it, and this demo is about making a 2.5D game, but the bigger reason is that I didn't want to have to write and maintain my own 2D engine. When I set out to make this RPG, I experimented earlier with a plugin I called Studio 2D that was 100% 2D drawn completely in UI. I got as far as importing and slicing tile sets, a map editor, draw order, collision, and I even had a small RPG running on it, all with AI-generated art assets. But the cost of building an engine to then build the game on top of wasn't something I had the patience for or interest in maintaining.

This 2D plugin is actually also available as an open source resource for you. Again, not necessarily recommend this as something to actually make a real project on, but this exists just to give you an idea of what it cost to make a pure 2D game in the actual technical sense where it's just all UI all the way down. TLDR, when making a 2D or 2.5D game on Roblox, it's much easier to actually use the 3D Roblox engine and then put all the effort into making it look 2D, which is what we're going to be looking into next.

All right, creating the environment. So how do I make a 3D world look 2D? Well, pause for a minute that we're making a 2.5D game and say we're actually making a 2D game. The great place to start for that is the camera, and if you're really trying to make it look 2D, you'll want to use the orthographic camera which gets rid of all of the perspective. From there, it's just a matter of draw order, which is in what order your layers appear to the camera. With your character in the midground, you'll need to see a foreground and background element and there you go. You got a 2D looking side scroller. To make it look 2.5D though, all you need to do is then switch back to the perspective camera, choose an angle you think looks aesthetic, and then build the 3D world around your character.

## How to make a 2.5D game on Roblox: Creating the environment ([4:20](https://www.youtube.com/watch?v=FsLTH64iWPw&t=260s))

In this demo, I used actual 3D geometry with pixelated textures and a few 2D cards made with headless blender and chatGPT images 2.6. The blur is the other half of the look. Roblox's depth of field barely blurs what's close to the camera, so everything in the foreground gets a pre-blurred copy of its texture. And since we're actually using the Roblox engine, we get access to its lighting too. So to get these cloud-like shadows on the ground, all I had to do was put some circle-shaped parts in the sky to block out the light and then slide them across like this.

## How to make a 2.5D game on Roblox: Lighting 2D characters ([5:25](https://www.youtube.com/watch?v=FsLTH64iWPw&t=325s))

But now that we've introduced light and shadows into the world, that brings us to our next challenge, which is how can we get our 2D billboards to actually interact with that light? And this is 100% my favorite part of the video, which is lighting 2D characters. Because billboards are 2D images stood up in a 3D world, you get some lighting for free, but that lighting is flat. Light needs to know which way a surface faces and a flat image has no shape for it to read, so all it can do is get brighter or darker. To get our characters to more meaningfully react to the light of the world, we have two options.

The first is to hand paint lighting variations onto the sprites themselves and then switch them out when conditions are met. For example, since we have this campfire here, each character in our party has lit variations: a dark one, plus four lit ones with a painted rim of light, one for each side of the fire that could be on, that get blended depending on which side of the fire the sprite is on and how close it is to it. So if sprite is at X location in relation to Y light source, render sprite Z. The hack for the shadow is to use the dark painting variation laid flat on the ground stretched away from the fire.

While this looks really cool, the trade-off for this is that if you're not using AI, this is a ton of extra work to manually repaint multiple sprite lighting variations and it only works for the lights you painted for. If you are using AI, this is like free because image generation is super cheap and you can get a ton of different lighting variations baked into your individual assets and it's incredible. The other way to get your 2D sprites to be lit by the 3D world is to turn them into lit quads, which is my personal favorite because it looks amazing.

Look at this, you guys. It looks so cool. These are just one-by-one `Class.MeshPart` planes, and because your sprites are on planes now, they get cast shadows. The other benefit of your sprites being on mesh parts is that you get to use `Class.SurfaceAppearance`, which lets you use normal maps for more accurate lighting that are based on your sprite's color map. A downside to this though is that unlike animated image, a `Class.SurfaceAppearance` object can't be preloaded with a script. An `Enum.AnimatedImage` has every frame ready the first time it draws. A `Class.SurfaceAppearance` only loads its textures once something actually draws it and then streams them in low-res first.

## How to make a 2.5D game on Roblox: Lighting 2D characters ([7:25](https://www.youtube.com/watch?v=FsLTH64iWPw&t=445s))

The first time each lit sprite appears, it flashes white or draws as a blurry blob before it sharpens. The good news is that it only happens once a session, so you can warm them. If you stretch your loading screen and while the view is covered, you draw every character sprite atlas in front of the camera for a few seconds, you get rid of all of those problems only at the cost of having to artificially inflate your loading time.

## How to make a 2.5D game on Roblox: VFX ([7:47](https://www.youtube.com/watch?v=FsLTH64iWPw&t=467s))

All right, next up the VFX. For the effects, the trick is that you never draw them in Roblox at all. Every slash, fireball, and heal in this demo is a small three.js scene written in code. You describe the effect, like a gold crescent slash with embers that drift and sink, and then Claude writes it in code. Each frame is rendered out shrunk to the same pixelated grid as the sprites, snapped to a palette of eight colors or fewer and then packed into one flipbook sheet plus a second soft sheet for the glow.

In battle, each one is set off by a move. Pick attack and the warrior's third blow is the finisher. Pick heal and the cleric heals and the goblin mage throws its fireball on its own turn. And because the flipbook is just a sheet of frames, you can open any of them in Aseprite and paint over it by hand. The place file has every sheet and the repo has the three.js source if you want to see how it's built.

From everything else in the demo you might want to know about, like the weather, although we have a great video about weather over here made by Andrew, or the combat or this timing bar, honestly just throw Claude at it and it can tell you everything you want to know and you can riff on it and build your own games on top of it. And if you're not using AI, then you can just go pop the hood and take a look yourself. But really excited to continue to make these tech demos for you, show you what's possible to make in Roblox Studio, and continue to give you resources to help you make the things you see in your head faster and easier.
