---
title: Open Cloud memory store sorted maps
description: Explains how to use Open Cloud APIs to access and modify memory store sorted maps.
---

You can use the Open Cloud APIs to access memory store [sorted maps](../../../cloud-services/memory-stores/sorted-map.md) from external scripts and other tools. For setup that applies to every memory store data structure, such as API keys, quotas, and errors, see [Open Cloud memory stores](index.md).

A sorted map stores key-value pairs with an optional sort key and keeps them in order. Open Cloud access to your sorted maps unlocks use cases such as:

- Displaying a live leaderboard on an external website
- Operations tools that inspect or correct auction or trading state without joining a server
- Exporting a snapshot of a sorted map for debugging or analytics

## Differences from the Engine API

In addition to the [differences that apply to all data structures](index.md#differences-from-the-engine-api), sorted maps have the following differences:

- **No size operation**: Open Cloud has no equivalent of `Class.MemoryStoreSortedMap:GetSizeAsync()`. You can't get the number of items in a sorted map through Open Cloud.

- **Separate create and update operations**: `Class.MemoryStoreSortedMap:SetAsync()` creates or overwrites an item. In Open Cloud, Create fails if the key already exists. Update fails if the key doesn't exist, unless you set `allowMissing=true`.

- **Conditional updates with etags**: Instead of the transform function of `Class.MemoryStoreSortedMap:UpdateAsync()`, Open Cloud uses an `etag` for compare-and-set updates. See [Update an item](#update-an-item).

- **Filters instead of bounds**: `Class.MemoryStoreSortedMap:GetRangeAsync()` takes exclusive lower and upper bound tables. The Open Cloud List operation takes a `filter` expression on `id` and `sortKey` instead. See [List items](#list-items).

- **Two sort key fields**: `Class.MemoryStoreSortedMap:SetAsync()` takes one sort key that can be a number or a string. Open Cloud uses separate `numericSortKey` and `stringSortKey` fields. Set at most one of them.

## Endpoints

All sorted map endpoints share the following base URL:

```text
https://apis.roblox.com/cloud/v2/universes/{universe_id}/memory-store/sorted-maps/{sorted_map_id}
```

| Operation   | Method and path           | Scope                           |
| ----------- | ------------------------- | ------------------------------- |
| Create item | `POST /items?id={id}`     | `memory-store.sorted-map:write` |
| Get item    | `GET /items/{item_id}`    | `memory-store.sorted-map:read`  |
| Update item | `PATCH /items/{item_id}`  | `memory-store.sorted-map:write` |
| Delete item | `DELETE /items/{item_id}` | `memory-store.sorted-map:write` |
| List items  | `GET /items`              | `memory-store.sorted-map:read`  |

## Items

Each sorted map item has the following fields:

| Field            | Description                                                                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path`           | The resource path of the item. Output only.                                                                                                              |
| `id`             | The item key. Keys are 1–128 characters and case-sensitive. URL-encode keys that contain special characters when you use them in a path.                 |
| `value`          | Any JSON value except `null`: a number, string, boolean, object, or array. The size limit is 32 KB.                                                      |
| `numericSortKey` | A numeric sort key. Optional. Don't set it together with `stringSortKey`.                                                                                |
| `stringSortKey`  | A string sort key. Optional. Don't set it together with `numericSortKey`.                                                                                |
| `ttl`            | The time to live, such as `"3600s"`. Required when you create or update an item. Must be greater than zero and at most `3888000s` (45 days). Input only. |
| `etag`           | A server-generated tag that identifies the current version of the item. Output only, except when you send it in an update for compare-and-set.           |
| `expireTime`     | The time the item expires, as an RFC 3339 timestamp. Responses return `expireTime` instead of `ttl`. Output only.                                        |

Sorted maps also have the Engine API [sort key size limit](../../../cloud-services/memory-stores/sorted-map.md#limits) and the [size limits](../../../cloud-services/memory-stores/index.md#data-structure-size-limits) for a single sorted map. Items sort the same way as in the Engine API. For the sort order, see [Add or overwrite data](../../../cloud-services/memory-stores/sorted-map.md#add-or-overwrite-data).

## Create an item

Create adds a new item and fails if an item with the same key already exists. Pass the key in the `id` query parameter:

```bash
curl -X POST \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/sorted-maps/Leaderboard/items?id=player-1234" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"value": {"name": "Player1234"}, "numericSortKey": 1500, "ttl": "3600s"}'
```

The response contains the created item, including its `etag` and `expireTime`.

## Get an item

Get returns the value, sort key, `etag`, and `expireTime` of an item:

```bash
curl "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/sorted-maps/Leaderboard/items/player-1234" \
  -H "x-api-key: $API_KEY"
```

## Update an item

Update replaces the value, sort key, and TTL of an existing item:

```bash
curl -X PATCH \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/sorted-maps/Leaderboard/items/player-1234" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"value": {"name": "Player1234"}, "numericSortKey": 1720, "ttl": "3600s"}'
```

<Alert severity="warning">
Update replaces the stored sort key with the one in the request. If you omit both `numericSortKey` and `stringSortKey`, Update clears the sort key of the item. To keep the sort key, include it in every update.
</Alert>

Update supports two optional behaviors:

- **Upsert**: Set the `allowMissing=true` query parameter to create the item if it doesn't exist. By default, updating a missing item fails.
- **Compare-and-set**: Include the `etag` from a previous Get or List in the request body. The update succeeds only if the item hasn't changed since you read it. Use this to avoid overwriting concurrent changes from game servers.

You can't combine `etag` and `allowMissing=true` in the same request.

## Delete an item

```bash
curl -X DELETE \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/sorted-maps/Leaderboard/items/player-1234" \
  -H "x-api-key: $API_KEY"
```

## List items

List returns a page of items in sort order. Each item includes its value, sort key, and `etag`. For example, the following request gets the 10 items with the highest sort keys:

```bash
curl "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/sorted-maps/Leaderboard/items?maxPageSize=10&orderBy=desc" \
  -H "x-api-key: $API_KEY"
```

```json
{
  "items": [
    {
      "path": "cloud/v2/universes/123/memory-store/sorted-maps/Leaderboard/items/player-1234",
      "id": "player-1234",
      "value": { "name": "Player1234" },
      "numericSortKey": 1720,
      "etag": "...",
      "expireTime": "2023-07-05T12:34:56Z"
    }
  ],
  "nextPageToken": "..."
}
```

List accepts the following query parameters:

- `maxPageSize`: The maximum number of items to return. Defaults to 1. The maximum is 200, and higher values are set to 200.
- `orderBy`: The sort direction, `asc` or `desc`. Defaults to `asc`.
- `filter`: An expression that limits the range of returned items. It supports the `id` and `sortKey` fields, the `<` and `>` operators, and `&&`. Both operators are exclusive, like the bounds of `Class.MemoryStoreSortedMap:GetRangeAsync()`. For example, `id > "player-1000" && id < "player-2000"` returns items with keys between those two values. URL-encode the expression in the query string, for example with `curl -G --data-urlencode 'filter=...'` or `URLSearchParams`.
- `pageToken`: The `nextPageToken` from a previous response. When you request the next page, use the same `orderBy` and `filter` values. You can change `maxPageSize`.

Keep requesting pages until the response has no `nextPageToken`.

## Request units

Sorted map operations consume request units from your game's [request unit quota](index.md#limits-and-quotas) as follows:

| Operation                   | Request units |
| --------------------------- | ------------- |
| Create, Get, Update, Delete | 1             |
| List                        | 1 per request |

A sorted map resides on a single partition, so every request to a sorted map counts toward the same [per-partition limit](../../../cloud-services/memory-stores/index.md#per-partition-limits).

For rate limits and common errors, see [Limits and quotas](index.md#limits-and-quotas) and [Errors](index.md#errors).
