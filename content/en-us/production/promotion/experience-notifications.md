---
title: Experience notifications
description: Send and schedule experience notifications from a server script with HttpService. Experience notifications help users keep up with their favorite experiences.
---

import Intro from '../../includes/experience-notifications/intro.md'
import Eligibility from '../../includes/experience-notifications/eligibility.md'
import ImplementationCreateNotificationString from '../../includes/experience-notifications/implementation-create-notification-string.md'
import DeliverySystem from '../../includes/experience-notifications/delivery-system.md'
import AnalyticsOverview from '../../includes/experience-notifications/analytics-overview.md'
import AnalyticsNotificationsSummary from '../../includes/experience-notifications/analytics-notification-summary.md'
import AnalyticsItemizedStats from '../../includes/experience-notifications/analytics-itemized-stats.md'
import Guidelines from '../../includes/experience-notifications/guidelines.md'

<Intro components={props.components} />

The experience notification system features the following:

- **Customizable notifications with parameters** &mdash; Full flexibility to customize the [notification message](#create-a-notification-string) with parameters, for example:

	<p><Chip label="Your gold goose egg has hatched!" size="large" color="primary" variant="outlined" /></p>
	<p><Chip label="Allie @LaterSk8er1 just beat your record on the Tokyo Tour track!" size="large" color="primary" variant="outlined" /></p>

- **Launch Data** &mdash; Include optional [launch data](#include-launch-and-analytics-data) that can be read through `Class.Player:GetJoinData()` when the notification recipient joins. This could involve routing a user to a coordinate location or personalizing their joining experience.

- **Analytics Support** &mdash; Track your reachable audience and the performance of your notifications in the [Creator Dashboard](https://create.roblox.com/dashboard/creations).

## Eligibility requirements

<Eligibility components={props.components} />

## Usage guidelines

<Guidelines components={props.components} />

## Implementation

Use `Class.HttpService` in a server script to:

- [Check opt-in](#check-notification-opt-in)
- [Send or schedule a notification](#send-an-experience-notification)
- [List scheduled notifications](#list-scheduled-notifications)
- [Cancel a scheduled notification](#cancel-a-scheduled-notification)

To send or schedule a notification, first [create a notification string](#create-a-notification-string) in Creator Dashboard. For request and response details, see the [Notifications API reference](/cloud/reference/features/notifications).

### Set up direct Open Cloud requests

Call the Notifications API with `Class.HttpService:RequestAsync()` from a server `Class.Script` in `Class.ServerScriptService`.

1. In Studio, open a published experience and enable **Allow HTTP Requests** in **File** ⟩ **Experience Settings** ⟩ **Security**.
2. [Create an Open Cloud API key](../../cloud/auth/api-keys.md#create-api-keys) scoped to the experience. Use `user.user-notification:read` to check opt-in or list notifications, and `user.user-notification:write` to create or cancel them. The account associated with the key must have edit access to the experience.
3. Store the key as a [secret](../../cloud-services/secrets.md) named `API_KEY` for `apis.roblox.com`. For local Studio playtesting, use **Local Secrets** in the same **Security** settings. For live servers or collaborative testing, use the experience's secrets store. Pass the secret returned by `Class.HttpService:GetSecret()` as the `x-api-key` header.

### Create a notification string

<ImplementationCreateNotificationString components={props.components} />

### Send an experience notification

Eligible, [opted-in](https://en.help.roblox.com/hc/en-us/articles/24769602332692-Out-of-Experience-Notifications) users age 13+ receive notifications in their Roblox notification stream. They can click **Join** to open the experience, where you can use [launch data](#include-launch-and-analytics-data) to customize where they spawn.

<img src="../../assets/open-cloud/experience-notifications/Notification-Stream.png" width="393" alt="Notifications stream on the Roblox app" />

After you [set up direct Open Cloud requests](#set-up-direct-open-cloud-requests) and [create a notification string](#create-a-notification-string), call [Create User Notification](/cloud/reference/features/notifications#Cloud_CreateUserNotification) with a write-scoped key. Replace `123456789` with the recipient's `Class.Player.UserId` and replace the example `messageId` with your notification string's asset ID.

Before sending, you can [check whether the recipient has opted in](#check-notification-opt-in).

```lua title="Send an experience notification"
local HttpService = game:GetService("HttpService")
local recipientUserId = 123456789
local universeId = game.GameId
assert(universeId > 0, "Open a published experience before running this script.")

local hasSecret, apiKey = pcall(function()
	return HttpService:GetSecret("API_KEY")
end)
if not hasSecret then
	error("Add the API_KEY secret and enable Allow HTTP Requests.")
end

local scheduleTime = nil
local userNotification = {
	source = { universe = string.format("universes/%d", universeId) },
	payload = {
		messageId = "5dd7024b-68e3-ac4d-8232-4217f86ca244",
		type = "MOMENT",
		scheduleTime = scheduleTime,
	},
}

local sent, result = pcall(function()
	return HttpService:RequestAsync({
		Url = string.format("https://apis.roblox.com/cloud/v2/users/%d/notifications", recipientUserId),
		Method = "POST",
		Headers = {
			["x-api-key"] = apiKey,
			["Content-Type"] = "application/json",
		},
		Body = HttpService:JSONEncode(userNotification),
	})
end)
if not sent then
	error("Create User Notification request failed.")
end
if not result.Success then
	error(string.format("Could not create the notification (HTTP %d).", result.StatusCode))
end

local decoded, created = pcall(function()
	return HttpService:JSONDecode(result.Body)
end)
if not decoded or type(created) ~= "table" or type(created.id) ~= "string" or created.id == "" then
	error("Create User Notification did not return a notification ID.")
end
local notificationId = created.id
print("Created notification:", notificationId)
```

By default, the script omits `payload.scheduleTime` and requests immediate delivery. To schedule delivery, set `scheduleTime` to a future UTC timestamp in ISO 8601 format. For example, replace `local scheduleTime = nil` with the following line to schedule the notification 1 hour from now:

```lua title="Schedule a notification for one hour from now"
local scheduleTime = DateTime.fromUnixTimestamp(DateTime.now().UnixTimestamp + 3600):ToIsoDate()
```

If `scheduleTime` isn't in the future when the server processes the request, the API returns HTTP 400 (Bad Request). Save `notificationId` from a successful Create response if you might need to [cancel the scheduled notification](#cancel-a-scheduled-notification).

### List scheduled notifications

Use [List Scheduled Notifications](/cloud/reference/features/notifications#Cloud_ListScheduledNotifications) to look up notifications for one recipient in your experience. Follow the [direct request setup](#set-up-direct-open-cloud-requests) with a read-scoped key and replace `123456789` with the recipient's `Class.Player.UserId`.

The request is a `GET` with no body. The URL-encoded `filter` must contain one quoted universe path, one quoted user path, and one unquoted state: `Scheduled`, `Sent`, `Cancelled`, or `Dropped`. This example uses `Scheduled` and follows `nextPageToken` even when a page is short or empty.

```lua title="List scheduled notifications"
local HttpService = game:GetService("HttpService")
local recipientUserId = 123456789
local universeId = game.GameId
local apiKey = HttpService:GetSecret("API_KEY")

local filter = string.format(
	'universe=="universes/%d"&&user=="users/%d"&&state==Scheduled',
	universeId,
	recipientUserId
)
local baseUrl = "https://apis.roblox.com/cloud/v2/notifications?filter=" .. HttpService:UrlEncode(filter)

local notifications = {}
local pageToken
repeat
	local url = baseUrl
	if pageToken then
		url ..= "&pageToken=" .. HttpService:UrlEncode(pageToken)
	end
	local response = HttpService:RequestAsync({
		Url = url,
		Method = "GET",
		Headers = { ["x-api-key"] = apiKey },
	})
	assert(response.Success, string.format("Could not list scheduled notifications (HTTP %d).", response.StatusCode))

	local page = HttpService:JSONDecode(response.Body)
	for _, notification in ipairs(page.notifications or {}) do
		table.insert(notifications, notification)
	end
	pageToken = page.nextPageToken
until not pageToken or pageToken == ""

print(string.format("Found %d scheduled notifications.", #notifications))
```

Use a notification's `id` from the returned `notifications` array to cancel it. The optional `pageSize` defaults to 10 when omitted or set to 0 and is capped at 100. To continue, send the same filter and pass the opaque `nextPageToken` as the URL-encoded `pageToken` query parameter. A missing or empty token marks the last page.

### Cancel a scheduled notification

To stop a notification that is still scheduled, call [Cancel Scheduled Notification](/cloud/reference/features/notifications#Cloud_CancelScheduledNotification): `POST /cloud/v2/notifications/{notificationId}:cancel`. Use a write-scoped key and no request body. Replace `{notificationId}` with the notification `id` returned by Create or List. The `messageId` in the payload identifies the reusable message template; the notification `id` identifies this particular scheduled delivery.

On success, the API returns HTTP 200 with an empty JSON object (`{}`). A notification that was already sent, dropped, or cancelled cannot be cancelled.

### Customize notifications using parameters

To customize the notification for each recipient, you can include **parameters** in the [notification string](#create-a-notification-string), then customize the parameters when calling the API. For example, you can define the notification string as:

<p><Chip label="{userId-friend} beat your high score by {points} points! Time to level up?" size="large" color="primary" variant="outlined" /></p>

Use the asset ID for this template as `messageId`. In the [Create example](#send-an-experience-notification), add the following before the request to set the `userId-friend` and `points` parameters:

```lua title="Customize Notification Using Parameters"
userNotification.payload.parameters = {
	["userId-friend"] = { int64Value = 3702832553 },
	points = { stringValue = "5" },
}
```

### Check notification opt-in

To check whether a user has opted in to notifications from your experience, call [Get User Notification Opt-In](/cloud/reference/features/notifications#Cloud_GetUserNotificationOptIn): `GET /cloud/v2/notification-opt-in?user=users%2F123456789&universe=universes%2F987654321`. Use a read-scoped key and replace the example IDs with the recipient's `Class.Player.UserId` and the experience's `Class.DataModel.GameId`. Use `Class.HttpService:UrlEncode()` on each query value, such as `users/123456789`.

On HTTP 200, decode the response and read the boolean `isOptedIn`. If it's `false`, skip creating the notification. If it's `true`, you can try to create one; delivery still depends on opt-in at send time and the usual delivery rules. To ask a user to opt in, see [Prompt users to enable notifications](#prompt-users-to-enable-notifications).

### Prompt users to enable notifications

To ask users age 13+ to enable notifications, use `Class.ExperienceNotificationService:PromptOptIn()` in a `Class.LocalScript`. The server-side [opt-in check](#check-notification-opt-in) only reads the user's current preference.

<img src="../../assets/promotion/misc/In-Experience-Enable-Notifications.png" width="768" alt="The in-experience permission prompt encourages users to enable notifications" />

You can trigger the prompt in any suitable context within your experience that warrants a future notification. The prompt's text is not customizable and is standardized across all experiences.

The modal will **not** appear if the user:

- Is under the age of 13.
- Has already enabled notifications for your experience.
- Has already seen the permission prompt for your experience in the past 30 days.

To prompt users to enable notifications, you should first determine whether the user is eligible. Once confirmed, you can display the permission prompt to the user.

1. Call `Class.ExperienceNotificationService:CanPromptOptInAsync()`, wrapped in a `Global.LuaGlobals.pcall|pcall()` since it's an asynchronous network call that may occasionally fail.
2. If the user can be prompted, call `Class.ExperienceNotificationService:PromptOptIn()`.

```lua title="LocalScript - Notification Permission Prompt Implementation"
local ExperienceNotificationService = game:GetService("ExperienceNotificationService")

-- Function to check whether the player can be prompted to enable notifications
local function canPromptOptIn()
	local success, canPrompt = pcall(function()
		return ExperienceNotificationService:CanPromptOptInAsync()
	end)
	return success and canPrompt
end

local canPrompt = canPromptOptIn()
if canPrompt then
	local success, errorMessage = pcall(function()
		ExperienceNotificationService:PromptOptIn()
	end)
end

-- Listen to opt-in prompt closed event
ExperienceNotificationService.OptInPromptClosed:Connect(function()
	print("Opt-in prompt closed")
end)
```

### Include launch and analytics data

Use **launch data** to customize what happens when a recipient joins from a notification. Read the data with `Class.Player:GetJoinData()`; see [Include launch data](../../production/promotion/invite-prompts.md#include-launch-data) for an example. Use an **analytics category** to group notification performance in [Analytics](#analytics).

In the [Create example](#send-an-experience-notification), add either or both fields before sending the request. Launch data is limited to 200 bytes.

```lua title="Include Launch Data and Analytics Data"
userNotification.payload.joinExperience = { launchData = "TokyoTour" }
userNotification.payload.analyticsData = { category = "Race Results" }
```

## Delivery system

<DeliverySystem components={props.components} />

## Analytics

<AnalyticsOverview components={props.components} />

### Notifications summary

<AnalyticsNotificationsSummary components={props.components} />

### Itemized stats

<AnalyticsItemizedStats components={props.components} />

## API reference

For direct requests, see the [Notifications API reference](/cloud/reference/features/notifications). The following sections describe the optional Open Cloud Luau package.

### Include the package

The [Open Cloud Luau package](#createusernotification) can send or schedule notifications from a server script without an API key. In Studio, open the [Toolbox](../../projects/assets/toolbox.md), select **Creator Store** and **Models**, click **See All** under **Categories**, then select **Packages** and insert **Open Cloud**. In the [Explorer](../../studio/explorer.md), move the **OpenCloud** model into **ServerScriptService**.

<img src="../../assets/open-cloud/experience-notifications/Toolbox-Package.png" width="143" alt="Open Cloud package in the Toolbox" />

### Functions

#### createUserNotification

<Typography variant="body1" color="primary"><b>createUserNotification (</b>userId : [number](../../luau/numbers.md), userNotification : [UserNotification](#usernotification)<b>)</b> : [UserNotificationResult](#usernotificationresult)</Typography><br />

Sends or schedules a notification from a server script. Requires the recipient's `Class.Player.UserId` and a [UserNotification](#usernotification). On success, the notification ID is in `result.response.id`.

```lua title="Send a notification with the package"
local ServerScriptService = game:GetService("ServerScriptService")

local OCUserNotification = require(ServerScriptService.OpenCloud.V2.UserNotification)
local recipientUserId = 123456789

local result = OCUserNotification.createUserNotification(recipientUserId, {
	payload = {
		messageId = "5dd7024b-68e3-ac4d-8232-4217f86ca244",
		type = "MOMENT",
	},
})
if result.statusCode ~= 200 then
	error(string.format("Could not create the notification (HTTP %d).", result.statusCode))
end
```

### Types

#### UserNotification

Table containing details for a user notification. Its `payload` table requires `messageId` and `type` strings and accepts the optional fields listed below.

<table>
<thead>
  <tr>
    <th>Key</th>
		<th>Type</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>`messageId`</td>
		<td>string</td>
    <td>An ID that represents a customizable notification message template that you create in the [Creator Dashboard](https://create.roblox.com/dashboard/creations).</td>
  </tr>
  <tr>
    <td>`type`</td>
		<td>string</td>
    <td>The type of notification. Only `"MOMENT"` is currently supported.</td>
  </tr>
  <tr>
    <td>`scheduleTime`</td>
		<td>string</td>
    <td>An optional future UTC timestamp in ISO 8601 format. Omit it for immediate delivery.</td>
  </tr>
	<tr>
    <td>`parameters`</td>
		<td>table</td>
    <td>A table of parameters used to render a notification message template. See [Customize notifications using parameters](#customize-notifications-using-parameters) for example usage.</td>
  </tr>
	<tr>
    <td>`joinExperience`</td>
		<td>table</td>
    <td>A call-to-action that represents joining an experience. Currently supports a `launchData` key‑value pair which represents arbitrary data available to an experience when a user joins the experience from the notification; this value is limited to a maximum of 200 bytes. See [Include launch and analytics data](#include-launch-and-analytics-data) for example usage.</td>
  </tr>
	<tr>
    <td>`analyticsData`</td>
		<td>table</td>
    <td>Data for how analytics are reported. Currently supports a `category` key‑value pair which represents the notification category, used to group analytics data. See [Include launch and analytics data](#include-launch-and-analytics-data) for example usage.</td>
  </tr>
</tbody>
</table>

#### UserNotificationResult

A wrapper object that holds the response from a sent notification. Contains the following key‑value pairs:

<table>
<thead>
  <tr>
    <th>Key</th>
		<th>Type</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>`statusCode`</td>
		<td>number</td>
    <td>The HTTP status code for the request.</td>
  </tr>
  <tr>
    <td>`error`</td>
		<td>table</td>
    <td>Table containing `code` and `message` keys describing the GRPC error code and the error message, respectively.</td>
  </tr>
	<tr>
    <td>`response`</td>
		<td>table</td>
    <td>Table containing `id` and `path` keys describing a unique UUID and the resource path of the user notification, respectively.</td>
  </tr>
</tbody>
</table>
