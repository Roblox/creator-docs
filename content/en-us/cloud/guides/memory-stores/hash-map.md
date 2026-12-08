---
title: Open Cloud memory store hash maps
description: Explains how to use Open Cloud APIs to access and modify memory store hash maps.
---

You can use the Open Cloud APIs to access memory store [hash maps](../../../cloud-services/memory-stores/hash-map.md) from external scripts and other tools. For setup that applies to every memory store data structure, such as API keys, quotas, and errors, see [Open Cloud memory stores](index.md).

A hash map stores ephemeral key-value pairs for a single game. Each item has a key, a JSON value, and a time to live (TTL). Items vanish when their TTL expires, so use hash maps for fast, transient state shared across servers, such as sessions, matchmaking state, and caches. For data that needs to persist, use [data stores](../data-stores/index.md).

Open Cloud access to your hash maps unlocks use cases such as:

- Operations tools that inspect or correct live session state without joining a server
- External services that seed or update shared game state, such as event configuration, before servers read it
- Exporting a snapshot of a hash map for debugging or analytics

## Differences from the Engine API

In addition to the [differences that apply to all data structures](index.md#differences-from-the-engine-api), hash maps have the following differences:

- **Separate create and update operations**: `Class.MemoryStoreHashMap:SetAsync()` creates or overwrites an item. In Open Cloud, Create fails if the key already exists. Update fails if the key doesn't exist, unless you set `allowMissing=true`.

- **Conditional updates with etags**: Instead of the transform function of `Class.MemoryStoreHashMap:UpdateAsync()`, Open Cloud uses an `etag` for compare-and-set updates. See [Update an item](#update-an-item).

- **Listing returns keys only**: `Class.MemoryStoreHashMap:ListItemsAsync()` returns keys and values, but the Open Cloud List Keys operation returns only keys. To read values, call Batch Get with the returned keys. See [Read an entire hash map](#read-an-entire-hash-map).

## Endpoints

All hash map endpoints share the following base URL:

```text
https://apis.roblox.com/cloud/v2/universes/{universe_id}/memory-store/hash-maps/{hash_map_id}
```

| Operation       | Method and path           | Scope                         |
| --------------- | ------------------------- | ----------------------------- |
| Create item     | `POST /items?id={id}`     | `memory-store.hash-map:write` |
| Get item        | `GET /items/{item_id}`    | `memory-store.hash-map:read`  |
| Update item     | `PATCH /items/{item_id}`  | `memory-store.hash-map:write` |
| Delete item     | `DELETE /items/{item_id}` | `memory-store.hash-map:write` |
| List keys       | `GET /items`              | `memory-store.hash-map:read`  |
| Batch get items | `POST /items:batchGet`    | `memory-store.hash-map:read`  |

## Items

Each hash map item has the following fields:

| Field        | Description                                                                                                                                                                                   |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path`       | The resource path of the item, such as `cloud/v2/universes/123/memory-store/hash-maps/Sessions/items/session-42`. Output only.                                                                |
| `id`         | The item key. Keys are 1–128 characters and case-sensitive. URL-encode keys that contain special characters when you use them in a path.                                                      |
| `value`      | Any JSON value except `null`: a number, string, boolean, object, or array. The value size limit matches the Engine API limit of 32 KB.                                                        |
| `ttl`        | The time to live, such as `"3600s"`. Required when you create or update an item. Must be greater than zero and at most `3888000s` (45 days). Input only.                                      |
| `etag`       | A server-generated tag that identifies the current version of the item. Output only, except when you send it in an update for compare-and-set.                                                |
| `expireTime` | The time the item expires, as an RFC 3339 timestamp. Create, Get, and Update responses return `expireTime` instead of `ttl`. Batch Get and List Keys responses don't include it. Output only. |

## Create an item

Create adds a new item and fails if an item with the same key already exists. Pass the key in the `id` query parameter:

```bash
curl -X POST \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/hash-maps/Sessions/items?id=session-42" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"value": {"players": 4, "map": "arena"}, "ttl": "3600s"}'
```

The response contains the created item, including its `etag` and `expireTime`.

## Get an item

Get returns the value, `etag`, and `expireTime` of an item:

```bash
curl "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/hash-maps/Sessions/items/session-42" \
  -H "x-api-key: $API_KEY"
```

## Update an item

Update replaces the value and TTL of an existing item:

```bash
curl -X PATCH \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/hash-maps/Sessions/items/session-42" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"value": {"players": 5, "map": "arena"}, "ttl": "3600s"}'
```

Update supports two optional behaviors:

- **Upsert**: Set the `allowMissing=true` query parameter to create the item if it doesn't exist. By default, updating a missing item fails.
- **Compare-and-set**: Include the `etag` from a previous Get in the request body. The update succeeds only if the item hasn't changed since you read it. Use this to avoid overwriting concurrent changes from game servers.

You can't combine `etag` and `allowMissing=true` in the same request.

## Delete an item

```bash
curl -X DELETE \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/hash-maps/Sessions/items/session-42" \
  -H "x-api-key: $API_KEY"
```

## List keys

List Keys returns a page of keys from the hash map. Each returned item contains only `path` and `id`. To read values, pass the keys to [Batch Get](#batch-get-items).

```bash
curl "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/hash-maps/Sessions/items?maxPageSize=200" \
  -H "x-api-key: $API_KEY"
```

```json
{
  "items": [
    {
      "path": "cloud/v2/universes/123/memory-store/hash-maps/Sessions/items/session-42",
      "id": "session-42"
    }
  ],
  "nextPageToken": "..."
}
```

List Keys accepts the following query parameters:

- `maxPageSize`: The approximate maximum number of keys to return. Defaults to 1. The maximum is 200, and higher values are set to 200. A page can contain a few more keys than requested.
- `pageToken`: The `nextPageToken` from a previous response.

List Keys has the following paging behavior:

- Each page scans at most five partitions, so a page can be empty and still include a `nextPageToken`. An empty page doesn't mean the hash map is empty. Keep requesting pages until the response has no `nextPageToken`.
- Listing isn't a point-in-time snapshot. The same key can appear more than once across pages, so de-duplicate keys on the client.

## Batch get items

Batch Get returns the items for 1–200 keys in one request:

```bash
curl -X POST \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/hash-maps/Sessions/items:batchGet" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keys": ["session-42", "session-43", "session-99"]}'
```

- The response omits keys that don't exist or have expired. There's no per-key error.
- Batch Get doesn't de-duplicate keys, so remove duplicates before sending a request.

## Read an entire hash map

Because List Keys returns only keys, reading every item in a hash map takes two steps:

1. Call List Keys until the response has no `nextPageToken`, and collect the keys into a set to remove duplicates.
2. Split the keys into chunks of 200 or fewer and call Batch Get for each chunk.

When [creating the API key](../../auth/api-keys.md) for this example, add the `memory-store.hash-map:read` scope.

<Tabs>

  <TabItem key = "1" label="Node.js">

```javascript title="readHashMap.js"
const apiKey = process.env.API_KEY;
if (!apiKey) {
  throw new Error('The API_KEY environment variable is not set.');
}

const universeId = '';
const hashMapId = 'Sessions';

const baseUrl = `https://apis.roblox.com/cloud/v2/universes/${universeId}/memory-store/hash-maps/${hashMapId}`;
const headers = { 'x-api-key': apiKey };

// Retries 429 and 5xx responses with exponential backoff.
async function fetchWithRetry(url, options = {}, maxAttempts = 5) {
  for (let attempt = 1; ; attempt++) {
    const response = await fetch(url, options);
    const retryable = response.status === 429 || response.status >= 500;
    if (!retryable || attempt === maxAttempts) {
      return response;
    }
    await new Promise((resolve) => setTimeout(resolve, 2 ** attempt * 1000));
  }
}

async function listAllKeys() {
  const keys = new Set();
  let pageToken;
  do {
    const url = new URL(`${baseUrl}/items`);
    url.searchParams.append('maxPageSize', '200');
    if (pageToken) {
      url.searchParams.append('pageToken', pageToken);
    }

    const response = await fetchWithRetry(url, { headers });
    if (!response.ok) {
      throw new Error(
        `List Keys failed (${response.status}): ${await response.text()}`
      );
    }

    // A page can be empty and still have a nextPageToken.
    const page = await response.json();
    for (const item of page.items ?? []) {
      keys.add(item.id);
    }
    pageToken = page.nextPageToken;
  } while (pageToken);
  return [...keys];
}

async function batchGet(keys) {
  const response = await fetchWithRetry(`${baseUrl}/items:batchGet`, {
    method: 'POST',
    headers: { ...headers, 'Content-Type': 'application/json' },
    body: JSON.stringify({ keys }),
  });
  if (!response.ok) {
    throw new Error(
      `Batch Get failed (${response.status}): ${await response.text()}`
    );
  }
  const result = await response.json();
  return result.items ?? [];
}

async function main() {
  const keys = await listAllKeys();
  const items = [];
  for (let i = 0; i < keys.length; i += 200) {
    items.push(...(await batchGet(keys.slice(i, i + 200))));
  }

  for (const item of items) {
    console.log(item.id, JSON.stringify(item.value));
  }
}

main();
```

To test, set the `API_KEY` environment variable and run the script:

```bash
export API_KEY=<your_key>
node readHashMap.js
```

  </TabItem>

  <TabItem key = "2" label="Python">

```python title="read_hash_map.py"
import os
import time
import requests

api_key = str(os.environ['API_KEY'])
headers = {'x-api-key': api_key}

universe_id = ''
hash_map_id = 'Sessions'

base_url = f'https://apis.roblox.com/cloud/v2/universes/{universe_id}/memory-store/hash-maps/{hash_map_id}'

# Retries 429 and 5xx responses with exponential backoff.
def request_with_retry(method, url, max_attempts=5, **kwargs):
    for attempt in range(1, max_attempts + 1):
        response = requests.request(method, url, headers=headers, **kwargs)
        retryable = response.status_code == 429 or response.status_code >= 500
        if not retryable or attempt == max_attempts:
            response.raise_for_status()
            return response
        time.sleep(2 ** attempt)

def list_all_keys():
    keys = set()
    page_token = None
    while True:
        params = {'maxPageSize': 200}
        if page_token:
            params['pageToken'] = page_token
        response = request_with_retry('GET', f'{base_url}/items', params=params)
        # A page can be empty and still have a nextPageToken.
        page = response.json()
        keys.update(item['id'] for item in page.get('items', []))
        page_token = page.get('nextPageToken')
        if not page_token:
            return list(keys)

def batch_get(keys):
    response = request_with_retry('POST', f'{base_url}/items:batchGet', json={'keys': keys})
    return response.json().get('items', [])

keys = list_all_keys()
items = []
for i in range(0, len(keys), 200):
    items.extend(batch_get(keys[i:i + 200]))

for item in items:
    print(item['id'], item['value'])
```

To test, set the `API_KEY` environment variable, install the `requests` library, and run the script:

```bash
export API_KEY=<your_key>
pip install requests
python3 read_hash_map.py
```

  </TabItem>

</Tabs>

Because hash maps change while you read them, the result isn't a point-in-time snapshot. Items can expire, change, or appear between the List Keys and Batch Get calls.

## Request units

Hash map operations consume request units from your game's [request unit quota](index.md#limits-and-quotas) as follows:

| Operation                   | Request units                                             |
| --------------------------- | --------------------------------------------------------- |
| Create, Get, Update, Delete | 1                                                         |
| List Keys                   | 1 per partition scanned, up to 5 per page                 |
| Batch Get                   | 1 per requested key, including missing and duplicate keys |

Unlike sorted maps and queues, a hash map spreads its items across partitions, so each request counts toward the [per-partition limit](../../../cloud-services/memory-stores/index.md#per-partition-limits) of the partition that holds the key. Requests to a single key can also be throttled by per-key limits.

For rate limits and common errors, see [Limits and quotas](index.md#limits-and-quotas) and [Errors](index.md#errors).
