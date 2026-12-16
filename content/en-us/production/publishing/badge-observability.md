---
title: Badge observability
description: Explains how to use the observability dashboard for badges (BadgeService).
---

The Badge Service observability dashboard provides real-time charts on the `Class.BadgeService` requests your game makes, broken down by API method, response status, request source, and place. Use it to confirm that badges are awarded as expected and to troubleshoot failed requests.

## Access the dashboard

The Badge Service dashboard is available for any game that uses `Class.BadgeService`, but you must either be the game owner or have [analytics group permissions](../../projects/groups.md#roles-and-permissions) to access the dashboard.

1. Navigate to the [Creations](https://create.roblox.com/dashboard/creations) page on the **Creator Hub**.
2. Under the **Creator Hub** dropdown, select your account or the group owning the target game.
3. Select the game.
4. In the **Monitoring** dropdown, select **Badge Service**.

## Available charts

- **Requests by API** on request count by [API method](#api-methods), such as `Class.BadgeService:AwardBadgeAsync()` or `Class.BadgeService:UserHasBadgeAsync()`.
- **Requests by status** on request count by [response status](#response-status-codes).
- **Requests by API and status** on response statuses returned by each API method.
- **Errors by API and status** on requests that returned an [error status](#error-statuses), broken down by API method and status. This chart excludes successful requests, so you can spot failures even when they're a small share of your traffic.

Use the **Source** selector at the top of the page to show requests made from game servers, from player clients, or both. Use the filters to narrow the charts to specific [API methods](#api-methods), [statuses](#response-status-codes), or places in your game.

Use the **Explore** button next to each chart to deep dive into that metric, compare the current period against past periods, or break down that metric by its available categories.

Each chart contains data for the past 28 days. The dashboard shows the last day by default, and you can select the last hour, the last 7 days, or a custom time range with the selector at the top of the page. You can view the data per minute, half hour, hour, or day.

Data from the most recent five minutes might be incomplete, so it's normal to see a drop at the end of the charts.

## Request sources

Each request is labeled with where it was made from:

| Source     | Description                                                               |
| ---------- | ------------------------------------------------------------------------- |
| **Server** | Requests made from a game server, such as from a `Class.Script`.          |
| **Client** | Requests made from a player's client, such as from a `Class.LocalScript`. |

## API methods

Each request is labeled with the `Class.BadgeService` method that made it:

| API                    | Methods                                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------------------- |
| `AwardBadge`           | `Class.BadgeService:AwardBadgeAsync()` and the deprecated `Class.BadgeService:AwardBadge()`     |
| `UserHasBadgeAsync`    | `Class.BadgeService:UserHasBadgeAsync()` and the deprecated `Class.BadgeService:UserHasBadge()` |
| `CheckUserBadgesAsync` | `Class.BadgeService:CheckUserBadgesAsync()`                                                     |
| `GetUserBadgesAsync`   | `Class.BadgeService:GetUserBadgesAsync()`                                                       |
| `GetBadgeInfoAsync`    | `Class.BadgeService:GetBadgeInfoAsync()`                                                        |

## Response status codes

The dashboard's **Requests by status**, **Requests by API and status**, and **Errors by API and status** charts include the status of each request, which you can use to understand usage and troubleshoot errors. For rate limits and batch sizes of each method, see the `Class.BadgeService` reference.

### Success statuses

These statuses mean the request completed. They appear in every chart except **Errors by API and status**.

| Status                 | API                                                               | Description                                                                                                                                                                                                                                                                                                   |
| ---------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OK`                   | `CheckUserBadgesAsync`, `GetUserBadgesAsync`, `GetBadgeInfoAsync` | The request succeeded.                                                                                                                                                                                                                                                                                        |
| `Awarded`              | `AwardBadge`                                                      | The badge was awarded to the player.                                                                                                                                                                                                                                                                          |
| `AlreadyAwarded`       | `AwardBadge`                                                      | The player already had the badge, so it wasn't awarded again. To avoid unnecessary requests, check ownership once, such as when the player joins, and cache the result or track awarded badges in your own state, so you don't call `Class.BadgeService:AwardBadgeAsync()` for badges the player already has. |
| `UserHasBadge`         | `UserHasBadgeAsync`                                               | The player has the badge.                                                                                                                                                                                                                                                                                     |
| `UserDoesNotHaveBadge` | `UserHasBadgeAsync`                                               | The player doesn't have the badge.                                                                                                                                                                                                                                                                            |

### Error statuses

These statuses mean the request failed. They appear in every chart, including **Errors by API and status**.

| Status                | Description                                                       | How to resolve                                                                                                                         |
| --------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `NotRunningOnServer`  | A server-only method was called from a client.                    | Award badges from a server-side `Class.Script`, not from a `Class.LocalScript`.                                                        |
| `NonLocalPlayerQuery` | A client queried badges for a player other than the local player. | In client scripts, only query badges for the local player. To query other players, make the request from a server-side `Class.Script`. |
| `UserNotInGame`       | The player to award the badge to isn't in the game server.        | Award badges only to players who are currently in the server.                                                                          |
| `InvalidBadgeId`      | The badge ID is invalid or doesn't exist.                         | Check that the badge ID matches a badge on the Creator Hub. See [Locate badge IDs](badges.md#locate-badge-ids).                        |
| `InvalidBadgeIds`     | A batch request contained a badge ID that isn't a number.         | Pass only numeric badge IDs to `Class.BadgeService:CheckUserBadgesAsync()` and `Class.BadgeService:GetUserBadgesAsync()`.              |
| `TooManyBadgeIds`     | A batch request contained more badge IDs than the method allows.  | Split the badge IDs into smaller batches.                                                                                              |
| `InvalidUserId`       | The user ID is invalid.                                           | Pass the `Class.Player.UserId` of a real player.                                                                                       |
| `Forbidden`           | The badge is disabled or doesn't belong to this game.             | Enable the badge on the Creator Hub, or award only badges that belong to this game.                                                    |
| `TooManyRequests`     | The request was rate limited.                                     | Make fewer requests, for example by caching results instead of querying the same badge repeatedly, and retry later.                    |
| `InternalError`       | The request failed because of an internal error.                  | Retry the request later. If the error persists, report it on the [Developer Forum](https://devforum.roblox.com).                       |
