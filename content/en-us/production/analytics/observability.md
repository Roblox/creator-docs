---
title: Observability
description: Explains how to use Observability to browse player sessions, read client and server logs, and debug issues in your game.
---

**Observability** is a set of tools for monitoring and debugging your game using data from real player sessions. Instead of reproducing a bug yourself or asking players to send you their logs, you can find the affected sessions, read the client logs from the player's device, and check details like place version, device, frame rate, memory, and events.

Observability contains two pages:

- **Sessions** — Browse player sessions and read the client logs and details for each one.
- **Server Management** — View server history and server logs. This page works the same as before and now sits next to **Sessions** so you can move between client and server data.

## Access Observability

To access Observability, you must be the game owner or have Edit permission for the game.

1. In the **Creator Hub**, navigate to the [Creations](https://create.roblox.com/dashboard/creations) page.
2. Select a game.
3. In the **Monitoring** dropdown, select **Observability**, then select **Sessions** or **Server Management**.

## Find sessions

The **Sessions** page lists recent player sessions with their status (**Active**, **Ended**, or **Crashed**), device info, start time, duration, min FPS, max memory usage, and place version. Each session includes metadata that helps you tell whether a problem is tied to an update, a device, or a specific part of your game.

<Alert severity="info">
Sessions are processed in 5-minute batches. New sessions and status changes (like a session ending) may take up to 5 minutes to show.
</Alert>

<img src="../../assets/analytics/observability/sessions-list.png" alt="The Sessions page listing recent player sessions with status, device, and performance columns." />

Use **Date range** and **Exit reason** to narrow the list, then select **Filter by** to filter on the following fields:

<table>
<thead>
<tr>
<th>Filter</th>
<th>Use it to</th>
</tr>
</thead>
<tbody>
<tr>
<td>Place and place version</td>
<td>Compare sessions before and after an update to see whether a new issue started with a specific release.</td>
</tr>
<tr>
<td>Contains funnel events</td>
<td>Find sessions where players reached a specific step in a [funnel](../../production/analytics/funnel-events.md).</td>
</tr>
<tr>
<td>Contains custom events</td>
<td>Find sessions where players triggered a specific [custom event](../../production/analytics/custom-events.md).</td>
</tr>
<tr>
<td>Has bug report</td>
<td>Find sessions that have a linked Player Support report.</td>
</tr>
<tr>
<td>Platform and OS</td>
<td>Isolate sessions on a specific device type or operating system.</td>
</tr>
<tr>
<td>Memory capacity (MB)</td>
<td>Isolate sessions on lower-memory devices that are more likely to hit out-of-memory exits.</td>
</tr>
<tr>
<td>Timestamp</td>
<td>Find sessions that were active during a specific time window.</td>
</tr>
</tbody>
</table>

## View session details

Select a session to open its logs and the **Session details** panel. Session details include:

- Place name and place version.
- Start time and session duration.
- Average FPS and memory usage.
- Platform, OS, and device memory.
- Data availability, such as **Logs**.
- **Player Support** requests linked to the session, if any.

<img src="../../assets/analytics/observability/session-details-panel.png" alt="The Session details panel showing place version, duration, FPS, and memory for a session." />

### Read client logs

Each session includes the client logs from the player's device. Client logs include only messages with **Warning** and **Error** severity. Every log line shows:

- The time the message was logged.
- The severity, either **Warning** or **Error**.
- The message, such as an error string with the script path and line number.

Use the **Date range** and **Severity** menus to narrow the logs. To see what was happening on the server during the same session, select **View Server logs**. This opens the server logs in **Server Management**.

## Player Support reports

<Alert severity="warning">
**Player Support** is available to creators in the early access group. It becomes available for all creators to opt in to in early 2027.
</Alert>

If you're in the **Player Support** early access group, every player report is linked to the session it was sent from. In the report's **Details** panel, select **Session details** to open the session and read the logs, place version, and events from that moment without switching back and forth with the player.

<img src="../../assets/analytics/observability/player-support-session-link.png" alt="A player report Details panel with a link to open the linked session details." />

In session details, sessions with reports list them under **Player support requests**.

## Server Management

**Server Management** is now part of Observability. **Server History** and server logs work the same as before. To restart servers from this page, see [Restart servers](../../projects/update-games.md#restart-servers).

## Access logs with Open Cloud

With the [Open Cloud APIs for client and server logs](/cloud/reference/features/observability#PlaySession_QueryPlaySessions), you can read the same logs from your own scripts, dashboards, or AI tools. You can also use the [Play Session Query API](../../cloud/guides/play-sessions.md) to pull sessions by metadata.

## Debug an onboarding drop after an update

Suppose you run a grocery store game and just published version 637. Your onboarding funnel shows fewer players finishing the **Stock your first shelf** step. No one is reporting a crash; players are just leaving.

1. **Spot the drop.** In your onboarding funnel, completion for the shelf step falls right after version 637 goes live.
2. **Find affected sessions.** In **Observability** > **Sessions**, filter to sessions on place version 637 that contain the `FUNNEL_TYPE_ONBOARDING` event and have a short session duration, such as one to two minutes.
3. **Rule out performance.** Open one of the sessions. Session details show a min FPS of 59.9 and max memory usage around 1 GB on a phone with 7.5 GB of memory, so performance isn't the cause.
4. **Read the logs.** A few seconds after the player reached the shelf step, the client logs show `PlayerScripts.TutorialController:58: attempt to index nil with 'Position'`.
5. **Fix the issue.** Line 58 points the tutorial arrow at `Shelf_A`, a part renamed in version 637. Update the reference and publish version 638.
6. **Confirm the fix.** Open a few new sessions on version 638. The error is gone, and completion for the shelf step returns to its earlier level.

## Related tools

Observability works alongside other monitoring tools:

- [Performance](../../production/analytics/performance.md) for aggregate client and server metrics, such as frame rate, memory, and crash rate. Use it to spot a regression, then use **Sessions** to investigate individual affected sessions.
- [Developer Console](../../studio/developer-console.md) for viewing logs and memory details while you test.
- [MicroProfiler](../../performance-optimization/microprofiler/use-microprofiler.md) for finding the source of frame rate drops.
