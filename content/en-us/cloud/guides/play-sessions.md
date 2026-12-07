---
title: Play session query guide
description: Explains how to use the Play Session Query Open Cloud API to list and filter individual play sessions for an experience.
---

The Play Session Query API lists individual play sessions for an experience. Use it to investigate crash reports, spot performance problems on specific platforms, follow up on player support requests, or see how far players get through an onboarding funnel. Field names, types, limits, and filter rules are documented in the [Open Cloud API reference](/cloud/reference/features/observability#PlaySession_QueryPlaySessions).

## Create an API key for play session queries

1. [Create an API key](../auth/api-keys.md#create-api-keys) on [Creator Dashboard](https://create.roblox.com/dashboard/credentials?activeTab=ApiKeysTab) and copy it somewhere safe. Make sure you perform the following settings:

   1. Add your experience to **Access Permissions**.
   2. Grant the **QueryPlaySessions** operation on the **universe-session-metadata-service** system.

2. Include the key in the `x-api-key` request header on every request.

<Alert severity="info">
The key acts as the user who owns it, and that user must be able to edit the experience. A request with no authenticated user returns `401`. A user who can't edit the experience returns `403`.
</Alert>

## Find your universe ID

All requests use your experience's universe ID:

1. Navigate to the [Creator Dashboard](https://create.roblox.com/dashboard/creations).
2. Select your experience.
3. Copy the **Universe ID** from the overview page.

## Query play sessions

1. Copy the API key to the `x-api-key` request header.
2. Replace `${UniverseId}` in the URL with your experience's universe ID.
3. Send a JSON body. An empty object `{}` lists sessions from the last 31 days.
4. Add any filters you need. Every filter is optional.
5. Send the request.

```bash title="Example Request"
curl --location 'https://apis.roblox.com/universe-session-metadata-service/v1/universes/${UniverseId}/play-sessions/query' \
--header 'x-api-key: ${ApiKey}' \
--header 'Content-Type: application/json' \
--data '{
    "startTime": "2026-10-01T00:00:00Z",
    "endTime": "2026-10-02T00:00:00Z"
}'
```

<Alert severity="info">
A successful query returns `200 OK` with a `playSessions` array.
</Alert>

## Query common scenarios

The following examples combine filters to answer common questions about your experience's play sessions.

### Crashed sessions

```bash title="Example Request"
curl --location 'https://apis.roblox.com/universe-session-metadata-service/v1/universes/${UniverseId}/play-sessions/query' \
--header 'x-api-key: ${ApiKey}' \
--header 'Content-Type: application/json' \
--data '{
    "exitReasons": ["Crashed"],
    "startTime": "2026-10-01T00:00:00Z",
    "endTime": "2026-10-08T00:00:00Z"
}'
```

### Low frame rate on phone

```bash title="Example Request"
curl --location 'https://apis.roblox.com/universe-session-metadata-service/v1/universes/${UniverseId}/play-sessions/query' \
--header 'x-api-key: ${ApiKey}' \
--header 'Content-Type: application/json' \
--data '{
    "platforms": ["Phone"],
    "minFps": { "max": 20 },
    "startTime": "2026-10-27T00:00:00Z",
    "endTime": "2026-10-28T00:00:00Z"
}'
```

### One place and version

```bash title="Example Request"
curl --location 'https://apis.roblox.com/universe-session-metadata-service/v1/universes/${UniverseId}/play-sessions/query' \
--header 'x-api-key: ${ApiKey}' \
--header 'Content-Type: application/json' \
--data '{
    "placeIds": [9876543210],
    "placeVersions": [42],
    "startTime": "2026-10-01T00:00:00Z",
    "endTime": "2026-10-08T00:00:00Z"
}'
```

### Sessions that reached a funnel step

```bash title="Example Request"
curl --location 'https://apis.roblox.com/universe-session-metadata-service/v1/universes/${UniverseId}/play-sessions/query' \
--header 'x-api-key: ${ApiKey}' \
--header 'Content-Type: application/json' \
--data '{
    "funnelName": "onboarding",
    "largestStep": 3,
    "startTime": "2026-10-01T00:00:00Z",
    "endTime": "2026-10-08T00:00:00Z"
}'
```

### Sessions with a player support request

```bash title="Example Request"
curl --location 'https://apis.roblox.com/universe-session-metadata-service/v1/universes/${UniverseId}/play-sessions/query' \
--header 'x-api-key: ${ApiKey}' \
--header 'Content-Type: application/json' \
--data '{
    "hasPlayerSupportRequest": true,
    "startTime": "2026-10-01T00:00:00Z",
    "endTime": "2026-10-08T00:00:00Z"
}'
```

### One session by ID

```bash title="Example Request"
curl --location 'https://apis.roblox.com/universe-session-metadata-service/v1/universes/${UniverseId}/play-sessions/query' \
--header 'x-api-key: ${ApiKey}' \
--header 'Content-Type: application/json' \
--data '{
    "playSessionIds": ["7b1a1a3c-8f1d-4f0a-9c2b-6d5e4f3a2b1c"],
    "startTime": "2026-10-01T00:00:00Z",
    "endTime": "2026-10-08T00:00:00Z"
}'
```

## Handle errors

The API reference lists all status codes. Error response bodies aren't problem-details objects, and their shape depends on the status code.

A `400` response body is a JSON string containing the validation message:

```json title="Example 400 Response"
"StartTime cannot be older than 31 days"
```

`401`, `403`, `500`, and `503` responses use an object with an `error` string:

```json title="Example 403 Response"
{
  "error": "User does not have permission to read the session metadata of this universe."
}
```
