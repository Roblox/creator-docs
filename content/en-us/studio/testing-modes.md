---
title: Studio testing modes
description: Explore the built-in Studio testing modes for games.
---

import BetaAlert from '../includes/beta-features/beta-alert.md'
import PlaytestModes from '../includes/studio/playtest-modes.md'

Because of the underlying [client-server model](../projects/client-server.md) of the Roblox Engine, it's important that you test your game in various modes before [releasing it to the public](../production/publishing/publish-games-and-places.md#release-games). All of the testing options are accessible in the left portion of the mezzanine.

<img src="../assets/studio/general/Mezzanine-Testing-Controls.png" width="800" alt="Testing controls indicated in Studio's mezzanine." />

## Playtesting

There are three common options for playtesting a game. Choose the desired option from the dropdown menu and click the **Play** button to its right to begin the playtest.

<img src="../assets/studio/general/Mezzanine-Testing-Mode-Test.png" width="800" alt="Test option in the testing modes dropdown of Studio's mezzanine." />

<PlaytestModes components={props.components} />

Once a playtest is running, additional options become available in the mezzanine.

<img src="../assets/studio/general/Mezzanine-Testing-Options.png" width="800" alt="Additional options available during a playtest from Studio's mezzanine." />

<table>
<thead>
	<tr>
		<th>Action</th>
		<th>Shortcut</th>
		<th>Description</th>
	</tr>
</thead>
<tbody>
	<tr>
		<td>**Pause**&nbsp;/&nbsp;**Resume**</td>
		<td></td>
		<td>Lets you [pause/resume physics and animations](#pauseresume).</td>
	</tr>
	<tr>
		<td>**Stop**</td>
		<td><kbd>Shift</kbd><kbd>F5</kbd></td>
		<td>Stops simulation of the game and resets all objects and instances to how they were before the playtest.</td>
	</tr>
	<tr>
		<td>**Client** / **Server**</td>
		<td></td>
		<td>During playtesting in a "solo" mode (**Test** or **Test&nbsp;Here**), toggles between **Client** mode and **Server** mode. See [toggle client/server](../studio/testing-modes.md#toggle-clientserver) for details.</td>
	</tr>
</tbody>
</table>

### Toggle client/server

When testing in either **Test** or **Test Here** mode, Studio runs two separate simulations&nbsp;— one [client](../projects/client-server.md#client) simulation and one [server](../projects/client-server.md#server) simulation&nbsp;— which can provide a more accurate impression of how the game will execute in production.

While solo playtesting, you can toggle between **Client** and **Server** modes by clicking the **Client/Server** toggle button. When you toggle, the button changes to reflect the current simulation mode.

<Grid container spacing={5}>
	<Grid item>
	<figure>
    <img src="../assets/studio/general/Mezzanine-Testing-Client.png" width="320" />
    <figcaption>Client</figcaption>
  </figure>
	</Grid>
	<Grid item>
	<figure>
    <img src="../assets/studio/general/Mezzanine-Testing-Server.png" width="320" />
    <figcaption>Server</figcaption>
  </figure>
	</Grid>
</Grid>

Depending on the simulation mode, control of your character and the camera changes as follows:

<Tabs>
<TabItem label="Client Mode">
	<figure>
    <img src="../assets/studio/debugging/Client-Server-Toggle-3D-Client.jpg" width="800" height="450" />
    <figcaption>In **Client** mode, the 3D viewport is surrounded by a **blue** border and the simulation uses your character controls and camera setup. This testing mode is a close simulation of the game running on the Roblox application, without multiple players.</figcaption>
  </figure>
</TabItem>
<TabItem label="Server Mode">
	<figure>
    <img src="../assets/studio/debugging/Client-Server-Toggle-3D-Server.jpg" width="800" height="450" />
    <figcaption>In **Server** mode, the 3D viewport is surrounded by a **green** border and your character is inserted but is not under your control. You can move about the place with a free‑floating camera, select objects, and inspect their properties.</figcaption>
  </figure>
</TabItem>
</Tabs>

Within the [Explorer](../studio/explorer.md) window hierarchy, certain objects only exist in their expected containers.

<GridContainer numColumns="2">
  <figure>
    <img src="../assets/studio/debugging/Client-Server-Toggle-Explorer-Client.png" width="320" alt="Explorer window showing items that exist on client only" />
    <figcaption>In **Client** mode, the expected client-side objects are present in the hierarchy, including those copied over from `Class.StarterPack` to the player's `Class.Backpack` and from `Class.StarterPlayer` into the player's `Class.PlayerScripts`.</figcaption>
  </figure>
  <figure>
    <img src="../assets/studio/debugging/Client-Server-Toggle-Explorer-Server.png" width="320" alt="Explorer window showing items that exist on server only" />
    <figcaption>In **Server** mode, the expected server-side objects are present in the hierarchy, including scripts in `Class.ServerScriptService` and objects you placed in `Class.ServerStorage`.</figcaption>
  </figure>
</GridContainer>

In the [Output](../studio/output.md) window, messages are labeled **blue** (client) or **green** (server), indicating their origin from either the client or server. For messages output from `Class.ModuleScript|ModuleScripts`, the label color is determined by whether the module was called from a client-side `Class.LocalScript` or from a server-side `Class.Script`.

<img src="../assets/studio/general/Output-Window-Client-Server-Labels.png" width="800" alt="Output window showing green label for server output and blue label for client output" />

### Pause/resume

While solo playtesting, the **Pause/Resume** button is useful for debugging ephemeral scenes and mechanisms, without disabling rendering.

<img src="../assets/studio/general/Mezzanine-Testing-Pause.png" width="800" alt="Pause/Resume button indicated in Studio's mezzanine." />

By default, pausing and resuming acts upon both the client **and** server. If you wish to pause or resume only the client **or** server:

1. Set the [client/server toggle](#toggle-clientserver) based on which simulation you want to pause/resume.
2. Click the small arrow on the **Pause/Resume** button and select the alternate option of **Pause/Resume&nbsp;Client** or **Pause/Resume&nbsp;Server**. Clicking the button will then pause or resume only that side of the simulation.

When the simulation is paused, you can **step forward** 1/60th of a second (60&nbsp;Hz) by clicking the **Step&nbsp;Forward** button. Like the **Pause/Resume** button to its left, clicking the small arrow lets you select stepping for only the client **or** server based on the [client/server toggle](#toggle-clientserver).

<img src="../assets/studio/general/Mezzanine-Testing-Step-Forward.png" width="800" alt="Step Forward button indicated in Studio's mezzanine." />

Note the following technical details in relation to pause/resume:

- Although `Class.Animation|Animations` are not based on physics, these toolbar buttons also pause/resume animations.
- Pausing or resuming has no effect on running scripts.
- Only the `Class.RunService` callbacks `Class.RunService.PreAnimation|PreAnimation`, `Class.RunService.PreSimulation|PreSimulation`, `Class.RunService.PostSimulation|PostSimulation`, and `Class.RunService.Stepped|Stepped` pause or resume through these toolbar buttons. Other callbacks (`Class.RunService.PreRender|PreRender`, `Class.RunService.Heartbeat|Heartbeat`, and `Class.RunService.RenderStepped|RenderStepped`) continue to fire, maintaining normal functionality of camera scripts, rendered visualizations, and plugins.

## Multi-client simulation

The **Server & Clients** option from the dropdown menu lets you launch multiple sessions of Studio, one acting as the server and each other acting as a client. This testing mode is a valuable tool for comparing how a client "sees" other clients within the game.

1. With the **Server & Clients** option selected in the dropdown menu, choose the number of client sessions to test. Usually 1–2 clients is sufficient, although you can simulate up to eight.

   <img src="../assets/studio/general/Mezzanine-Testing-Mode-Server-Clients.png" width="800" alt="Server & Clients option in the testing modes dropdown of Studio's mezzanine." />

1. Press the **Play** button or <kbd>F7</kbd> to begin the client-server simulation.
1. When you're finished testing, press the **End&nbsp;Session** button from any of the simulation sessions to close all simulated clients and the simulated server.

   <img src="../assets/studio/general/Mezzanine-Testing-End-Session.png" width="800" alt="End Session indicated in Studio's mezzanine" />

## Party simulation

The **Party Simulator** allows you to test and debug games that use party-related APIs directly within Studio, without needing to publish and coordinate multiple devices. This tool lets you configure and emulate parties for test players in your [Server & Clients](#multi-client-simulation) play tests.

When play testing, Party Simulator automatically assigns all test players to the configured simulated parties.

<img src="../assets/studio/general/Party-Simulator.png" width="480" alt="Party Emulator displaying simulated parties and various assignment options" />

If Party Simulator is enabled:

- Each `Class.Player.PartyId` property reflects the Party Simulator assignments.
- `Class.SocialService:GetPartyAsync()` returns a simulated table of party data.
- `Class.SocialService:GetPlayersByPartyId()` returns a list of `Class.Player` instances assigned to the provided `Class.Player.PartyId`.

You can adjust the number of local test players at any time using Studio's [Server & Clients](#multi-client-simulation) setting. When the test player count changes, the emulator automatically updates to include or remove players in the configuration.

## Collaborative testing

If you're working on a game with others in [collaboration](../projects/collaboration.md) mode, each collaborator can run their own Team Test session at the same time or join an existing session in the same place.

To start a new Team Test:

1. Open the testing modes dropdown in the mezzanine, select **New Team Test**, and press the **Play** button. Studio saves the place and starts a Team Test on its own server, named after you.

   <img src="../assets/studio/general/Mezzanine-Testing-Mode-Team-Test.png" width="640" alt="Testing modes dropdown showing New Team Test, a running Team Test under Team Tests, and its hover tooltip." />

To join a running Team Test:

1. Open the testing modes dropdown to view running Team Tests under **Team Tests**. Each entry shows the session name, player count, and runtime; hover over an entry to see who is in it.
1. Select a Team Test and press the **Play** button to join. Full sessions are disabled.

<Alert severity="info">
A Team Test runs the version of the place saved when it started. While you're in a Team Test, the testing modes dropdown is disabled until you click **Stop** to leave the session (or **End&nbsp;Session** to close it for all testers). Each account can be in one Team Test at a time per place, and up to the place's server size can join a session.
</Alert>

### Collaborator logs

During a Team Test, each collaborator's client output is shared with the session so that your team can debug together. Only client output is shared, and only while a collaborator is in the Team Test; leaving the Team Test stops sharing.

1. Click the context filter dropdown at the top of the **Output** window. A **Sources** section lists everyone in the session.
1. Check a name to show that collaborator's output, or check **All** to show everyone, including people who join later. Their messages appear prefixed with their name, such as `[builderman] Loaded 12 enemies`.

Note the following behaviors:

- Nobody is shown when a Team Test starts. Your own output is never affected by who you select in **Sources**; it keeps following your usual context and message-type filters.
- The **Remote Client** option in the context filter shows or hides everyone else's output at once, separately from your own **Client** output.
- Message-type filters (**Output**, **Info**, **Warning**, **Error**) and the text filter apply to collaborators' messages as well.
- When the Team Test ends, Studio restores the output you had before the session started.
- The **Sources** section only shows collaborators' client output, not the Team Test server's output.

Scripts, plugins, and command bar code can also read a collaborator's recent log history with `Class.LogService:GetLogHistoryAsync()`, passing the collaborator's `Class.Player.User`. To read the Team Test server's log history, pass `User.fromId(0)`. This method only works during a Team Test (it's disabled in solo playtesting and live games), returns up to the 512 most recent messages in the same format as `Class.LogService:GetLogHistory()`, and yields. It fetches logs over the network and can error, so wrap calls in `pcall`.

```lua
local LogService = game:GetService("LogService")
local Players = game:GetService("Players")

for _, player in Players:GetPlayers() do
	local ok, history = pcall(LogService.GetLogHistoryAsync, LogService, player.User)
	if not ok then
		warn(`Couldn't read {player.Name}'s logs: {history}`)
		continue
	end
	for _, entry in history do
		if entry.messageType == Enum.MessageType.MessageError then
			print(`[{player.Name}] {entry.message}`)
		end
	end
end

-- The Team Test server's log history
local ok, serverHistory = pcall(LogService.GetLogHistoryAsync, LogService, User.fromId(0))
if ok then
	print(`The server has {#serverHistory} log entries`)
end
```

## Device simulation

Use [Device Simulator](./device-simulator.md) to preview how your experience looks and behaves on a device you don't have in front of you, including its screen dimensions, pixel density, on-screen keyboard, and touch input. Device Simulator pairs with [Controller Emulator](./controller-emulator.md) to emulate the gamepads, VR controllers, handhelds, and TV remotes players use to control your experience.

## Network simulation

Use [Network Simulator](./network-simulator.md) to add latency, jitter, and packet loss to Studio [playtest](#playtesting) connections and reproduce the network conditions players encounter on wired, Wi-Fi, and mobile connections. This is especially useful for testing games that use [Server Authority](../projects/server-authority/index.md), since prediction and rollback/resimulation mechanisms are sensitive to networking conditions, and for testing `Class.UnreliableRemoteEvent|UnreliableRemoteEvents`, which might be lost or arrive out of order.

## Scripted testing

In addition to the interactive testing tools above, Studio exposes services that let you drive testing programmatically from a plugin or build pipeline. All three services are Studio-only and do nothing when run in a published experience.

<table>
	<thead>
		<tr>
			<th>Service</th>
			<th>Purpose</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>`Class.StudioDeviceSimulatorService`</td>
			<td>Scriptable [device simulation](./device-simulator.md). Browse device presets, switch the active device, override resolution and DPI, control orientation and scaling, and create custom device profiles that persist to disk.</td>
		</tr>
		<tr>
			<td>`Class.StudioTestService`</td>
			<td>Programmatic [multi-client simulation](#multi-client-simulation). Start a server with up to 8 simulated clients, add players mid-session, pass arguments into the test, trigger client disconnects, and end tests from the server.</td>
		</tr>
		<tr>
			<td>`Class.VirtualInput`</td>
			<td>Simulated mouse, keyboard, and pointer events that are processed exactly like real hardware input. Obtain an instance from `Class.UserInputService:CreateVirtualInput()`.</td>
		</tr>
	</tbody>
</table>

These services enable include cross-device multiplayer testing (cycle through device profiles and launch a multiplayer test at each), player join/leave stress testing, orientation regression testing, and end-to-end UI flow automation.

## VR headsets

If you'd like to support virtual reality (VR) headsets for your game, make sure to test or [emulate](#vr-emulation) VR in Studio.

### VR emulation

**VR emulation** lets you test VR games in Studio without a physical headset. Just like emulating any other device, use [Device Simulator](./device-simulator.md) to choose a **Headset** device such as **Meta&nbsp;Quest&nbsp;2** or **Meta&nbsp;Quest&nbsp;3**. [Controller Emulator](./controller-emulator.md) automatically selects the appropriate controller for the headset.

<Grid container spacing={1}>
<Grid item XSmall={12} Medium={6} Large={6} XLarge={6}><img src="../assets/studio/general/Controller-Emulator-VR.png" width="540" alt="The Controller Emulator with a Quest 3 controller." /></Grid>
<Grid item XSmall={12} Medium={6} Large={6} XLarge={6}><img src="../assets/studio/general/Emulator-Viewport-VR.jpg" width="716" alt="Emulator with a Quest 3 emulation." /></Grid>
</Grid>

The combination of a headset and multiple controllers, each with motion tracking, make VR emulation more complex:

- For motion tracking emulation, press <kbd>Alt</kbd><kbd>1</kbd> (<kbd>⌥</kbd><kbd>1</kbd>) to lock the mouse to and unlock the mouse from the viewport.

- Use <kbd>Shift</kbd><kbd>&larr;</kbd> or <kbd>Shift</kbd><kbd>&rarr;</kbd> to switch between common combinations of the headset, left controller, and right controller. For example, you might use the **Headset** option to look around as you walk forward with the left controller button, but then switch to the **Right&nbsp;Controller** when you need to use motion controls to aim at a target.

### Headset configuration

Studio supports testing for all VR headsets that are compatible with [OpenXR](https://www.khronos.org/openxr/), the open‑source industry standard providing access to VR.

<Alert severity="info">
Currently, testing in VR is only supported on Windows.
</Alert>

To enable Studio testing in VR, you must connect your headset to your PC and configure the OpenXR runtime **before** launching Studio. If you've already launched Studio, quit and complete the configuration steps first.

If you only have one VR headset, installing the corresponding VR app automatically configures the runtime for you. If you have multiple headsets, you must set up the runtime manually and make sure to **only** configure the one that you want to use for testing.

The following steps are for the two most common VR apps:

- SteamVR for headsets such as the HTC Vive and Valve Index.
- Oculus for headsets such as the Meta Quest and Oculus Rift.

<Tabs>
<TabItem label="Steam VR">

1. Install and open the SteamVR app on your computer.
2. Under **SteamVR Settings**, select the **Developer** tab. Then select **Show Advanced Settings**.
3. Set SteamVR as OpenXR runtime.
4. Turn the controllers on by pressing the **System** button until you hear a beeping sound.
   - To turn the controller off, press and hold the **System** button until you hear the same beeping sound.

If you follow the steps correctly, the status icons on the SteamVR app and the status lights on the hardware should all be green, indicating that the configuration is completed.

<Alert severity="info">
When you quit the SteamVR app, the controllers automatically turn off. The controllers also automatically turn off after being idle for a period of time.
</Alert>

</TabItem>
<TabItem label="Oculus VR">

1. Install and open the Oculus app on your computer.
2. Confirm that your device is connected and the status is ready.
3. Under **Settings / General** in the Oculus app, select **OpenXR Runtime**.
4. <Chip label="OPTIONAL" size="small" variant="outlined" /> Bring up the **Devices** tab and find your headset to confirm the configuration by checking if the status is green without errors.

<Alert severity="info">
When using Oculus VR, ensure the following:
- At minimum, Oculus drivers require an NVIDIA GeForce GTX 1060 graphics card or equivalent.
- If you are using a Quest 2 with a link cable, you must enable the link inside the headset.
</Alert>

</TabItem>
</Tabs>

### Roblox Quest app

You can test your game in the Roblox app on Quest without linking your headset to your computer. Use the following steps to access your game on your headset in this mode:

1. In Studio, [publish your game](../production/publishing/publish-games-and-places.md#publish-games).
2. Using your [Creator Dashboard](https://create.roblox.com/dashboard/creations) or the link in Studio, open the game page in your web browser.
3. On the game page, add the game to your favorites by clicking the **Favorite** icon.
4. Using your headset, open the standalone Roblox app.
5. Scroll down to the **Favorites** section in the home page and run your game.

### Studio VR mode

After [configuring your headset](#headset-configuration), you can turn on the Studio VR testing mode through the following steps:

1. In the **File** menu, select **Studio Settings**.
2. Select **Rendering**.
3. Under **General** settings, turn on **Enable VR Mode**.

You can now test your game using your VR headset using any of the available [playtest options](#playtesting). During a VR testing session, if your headset cable disconnects or you close the Roblox Studio Beta app on the headset, you'll need to restart Studio to re-run testing.

## Player emulation

For detailed emulation of game [localization](../production/localization/index.md) and content policies, you can test through the **Player&nbsp;Emulator**, accessible from Studio's **Test** menu.

With the emulator window open, toggle on **Enable Test Profile**. Emulation will remain as toggled (enabled or disabled) even if you close the window.

Lower down in the window, commonly used options include:

<table>
	<thead>
		<tr>
			<th>Option</th>
			<th>Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>**Locale**</td>
			<td>Lets you emulate a [localized](../production/localization/index.md) language while playtesting.</td>
		</tr>
		<tr>
			<td>**Pseudolocalize**</td>
			<td>Swaps out characters with similar but slightly different characters so that it's easy to identify which strings are going through the [translation](../production/localization/index.md) system. Enabling this helps you identify **unlocalized** text without having to change the emulation language. For example:<ul><li><Typography variant="body1">`Bloxy Cola` &nbsp;&rang;&nbsp; `ßℓôж¥ Çôℓá`</Typography></li><li><Typography variant="body1">`Dominus Empyreus` &nbsp;&rang;&nbsp; `Ðô₥ïñúƨ É₥ƥ¥řèúƨ`</Typography></li></ul></td>
		</tr>
		<tr>
			<td>**Elongate**</td>
			<td>Elongates text strings by a factor defined via the slider. For example:<ul><li><Typography variant="body1">`Bloxy Cola` &nbsp;&rang;&nbsp; `Bloooxyy Coolaa` (50% longer)</Typography></li><li><Typography variant="body1">`Dominus Empyreus` &nbsp;&rang;&nbsp; `Doomiinuus Eempyyreus` (30% longer)</Typography></li></ul>Using elongation helps you identify places where your user interfaces might not be able to handle text that's longer than the default translated text. Note that Spanish is on average 30% longer than English and the equivalent for German is even longer. Also note that this only affects text that goes through the [translation](../production/localization/index.md) system.</td>
		</tr>
		<tr>
			<td>**Region**</td>
			<td>Lets you emulate a player's country/region while playtesting; this selection may impact other toggles and checkboxes in the window as outlined in `Class.PolicyService:GetPolicyInfoForPlayerAsync()|GetPolicyInfoForPlayerAsync()`.</td>
		</tr>
	</tbody>
</table>
