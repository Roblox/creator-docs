---
title: Open Cloud memory stores
description: Explains how to use Open Cloud APIs to access and modify memory store queues, sorted maps, and hash maps.
---

In addition to accessing memory stores from the Engine API in Studio or live games (`Class.MemoryStoreService`), you can use the Open Cloud APIs to access memory store data structures from external scripts and other tools:

- [Queues](queue.md): Add items, read items, and discard items that you've processed.
- [Sorted maps](sorted-map.md): Create, get, update, delete, and list items in sort order.
- [Hash maps](hash-map.md): Create, get, update, and delete items, list keys, and get items in batches.

Open Cloud access to your memory stores unlocks use cases such as:

- Operations tools that inspect or correct live session or matchmaking state without joining a server
- External services that seed or update shared game state, such as event configuration, before servers read it
- Backend services that add work to a queue for game servers to process
- Exporting a snapshot of a sorted map or hash map for debugging or analytics

Open Cloud doesn't have an equivalent for every Engine API method. For example, you can't get the size of a queue or sorted map through Open Cloud. Before you build a tool around a specific method, check [Engine API coverage](#engine-api-coverage).

## Engine API coverage

The following tables map each Engine API method to its Open Cloud operation. Methods marked **Not available** have no Open Cloud equivalent.

### Queues

| Engine API                              | Open Cloud                              | Notes                                                                               |
| --------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------- |
| `Class.MemoryStoreQueue:AddAsync()`     | [Create item](queue.md#add-an-item)     | The TTL is optional and defaults to 45 days.                                        |
| `Class.MemoryStoreQueue:ReadAsync()`    | [Read items](queue.md#read-items)       | There's no `waitTimeout`. If no items are available, Read returns `404` right away. |
| `Class.MemoryStoreQueue:RemoveAsync()`  | [Discard items](queue.md#discard-items) | Takes the read ID that Read returns.                                                |
| `Class.MemoryStoreQueue:GetSizeAsync()` | **Not available**                       | You can't get the number of items in a queue.                                       |

### Sorted maps

| Engine API                                   | Open Cloud                                                                                 | Notes                                                                                        |
| -------------------------------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| `Class.MemoryStoreSortedMap:GetAsync()`      | [Get item](sorted-map.md#get-an-item)                                                      |                                                                                              |
| `Class.MemoryStoreSortedMap:SetAsync()`      | [Create item](sorted-map.md#create-an-item) or [Update item](sorted-map.md#update-an-item) | Create fails if the key exists. Update creates a missing item only with `allowMissing=true`. |
| `Class.MemoryStoreSortedMap:UpdateAsync()`   | [Update item](sorted-map.md#update-an-item)                                                | There's no transform function. Use an `etag` for compare-and-set updates.                    |
| `Class.MemoryStoreSortedMap:RemoveAsync()`   | [Delete item](sorted-map.md#delete-an-item)                                                |                                                                                              |
| `Class.MemoryStoreSortedMap:GetRangeAsync()` | [List items](sorted-map.md#list-items)                                                     | Set the range with a `filter` instead of bound tables.                                       |
| `Class.MemoryStoreSortedMap:GetSizeAsync()`  | **Not available**                                                                          | You can't get the number of items in a sorted map.                                           |

### Hash maps

| Engine API                                  | Open Cloud                                                                             | Notes                                                                                        |
| ------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `Class.MemoryStoreHashMap:GetAsync()`       | [Get item](hash-map.md#get-an-item)                                                    |                                                                                              |
| `Class.MemoryStoreHashMap:SetAsync()`       | [Create item](hash-map.md#create-an-item) or [Update item](hash-map.md#update-an-item) | Create fails if the key exists. Update creates a missing item only with `allowMissing=true`. |
| `Class.MemoryStoreHashMap:UpdateAsync()`    | [Update item](hash-map.md#update-an-item)                                              | There's no transform function. Use an `etag` for compare-and-set updates.                    |
| `Class.MemoryStoreHashMap:RemoveAsync()`    | [Delete item](hash-map.md#delete-an-item)                                              |                                                                                              |
| `Class.MemoryStoreHashMap:ListItemsAsync()` | [List keys](hash-map.md#list-keys)                                                     | Returns keys only. To read values, call Batch Get with the returned keys.                    |
| None                                        | [Batch get items](hash-map.md#batch-get-items)                                         | Open Cloud only. Gets up to 200 items in one request.                                        |

### All data structures

| Engine API | Open Cloud                                 | Notes                                                      |
| ---------- | ------------------------------------------ | ---------------------------------------------------------- |
| None       | [Flush memory store](#flush-memory-stores) | Open Cloud only. Deletes all memory store data in a scope. |

## Differences from the Engine API

Although the Open Cloud APIs access the same underlying data structures as `Class.MemoryStoreService`, there are a few key differences that apply to all of them:

- **Universe ID**: Open Cloud API requests are stateless and can come from anywhere, so you must always provide the **universe ID**, the unique identifier of your game.

- **Live data only**: Open Cloud requests always read and write your game's live memory stores, not the separate memory stores that Studio uses for testing. The data structure endpoints have no parameter to select the Studio memory stores. Only [Flush](#flush-memory-stores) can target them.

- **Data serialization**: You must serialize item values to JSON before sending them and parse JSON responses on your own.

Each data structure page lists the differences that are specific to it.

## Endpoints and permissions

All memory store endpoints share the following base URL:

```text
https://apis.roblox.com/cloud/v2/universes/{universe_id}/memory-store
```

The memory store endpoints support [API key](../../auth/api-keys.md) authentication only, through the `x-api-key` header. They don't support OAuth 2.0.

When [creating an API key](../../auth/api-keys.md), add the memory store APIs that you need to the key, grant it access to your game, and select the scopes for the operations you call:

| Data structure      | Scope                           | Operations                            |
| ------------------- | ------------------------------- | ------------------------------------- |
| Queue               | `memory-store.queue:add`        | Create item                           |
| Queue               | `memory-store.queue:dequeue`    | Read items                            |
| Queue               | `memory-store.queue:discard`    | Discard items                         |
| Sorted map          | `memory-store.sorted-map:read`  | Get item, List items                  |
| Sorted map          | `memory-store.sorted-map:write` | Create item, Update item, Delete item |
| Hash map            | `memory-store.hash-map:read`    | Get item, List keys, Batch get items  |
| Hash map            | `memory-store.hash-map:write`   | Create item, Update item, Delete item |
| All data structures | `memory-store:flush`            | Flush memory store                    |
| All data structures | `memory-store:get`              | Get flush operation                   |

If the key lacks the required scope or isn't authorized for the universe in the request path, the request fails.

## Limits and quotas

Open Cloud requests count toward the same memory size and request unit quotas as `Class.MemoryStoreService` calls from your game. For quota formulas, see [Limits and quotas](../../../cloud-services/memory-stores/index.md#limits-and-quotas). Each data structure page lists the request units that its operations consume.

Requests can also be throttled by [per-partition limits](../../../cloud-services/memory-stores/per-partition-limits.md).

Each endpoint also has rate limits per API key owner and per IP address. The **Limits** section of each endpoint in the [API reference](/cloud/reference/features/storage) lists its documented rate limits. To read rate limit headers and handle throttling, see [Rate limits](../../reference/rate-limits.md).

## Errors

Memory store endpoints return the standard Open Cloud v2 [errors](../../reference/errors.md). Common causes include:

- `400`: The request is invalid, such as an item that breaks the item limits of its data structure.
- `401`: The `x-api-key` header is missing, or the API key is invalid or expired.
- `403`: The API key lacks the required scope or isn't authorized for the universe.
- `404`: The item doesn't exist. For queues, Read also returns `404` when no items are available.
- `409`: Create used a key that already exists (`ALREADY_EXISTS`), or Update included an `etag` that no longer matches the item (`ABORTED`). For an `etag` mismatch, get the item again, recompute your change from its current value, and retry the update with the new `etag`. Don't resend the value you computed earlier, because that overwrites the concurrent change.
- `429`: The request is rate limited, or a write would exceed a quota or limit. These include your game's memory size quota and the [size limits](../../../cloud-services/memory-stores/index.md#data-structure-size-limits) of a single queue or sorted map. To free memory, delete items or let them expire. As a last resort, you can [flush memory stores](#flush-memory-stores), but a flush deletes all memory store data in the scope you choose, not just the data structure that's using the memory.

Retry `429` responses with exponential backoff.

## Flush memory stores

The [Flush Memory Store](/cloud/reference/features/storage#Cloud_FlushMemoryStore) endpoint deletes all memory store data in a universe. Unlike the data structure endpoints, Flush takes a `scope` query parameter, so it can clear either your live memory stores or your Studio memory stores. For the steps, see [Flush memory stores with Open Cloud](../../../cloud-services/memory-stores/index.md#flush-memory-stores-with-open-cloud).

<Alert severity="warning">
A flush deletes all memory store data in the selected scope, not just one data structure. Only flush when your game can operate without that data.
</Alert>
