---
title: Open Cloud memory store queues
description: Explains how to use Open Cloud APIs to add, read, and discard items in memory store queues.
---

You can use the Open Cloud APIs to add, read, and discard items in memory store [queues](../../../cloud-services/memory-stores/queue.md) from external scripts and other tools. For setup that applies to every memory store data structure, such as API keys, quotas, and errors, see [Open Cloud memory stores](index.md).

A queue holds items in first-in-first-out order or by priority. Open Cloud access to your queues unlocks use cases such as:

- Backend services that add work for game servers to process, such as matchmaking requests from an external lobby
- External workers that read and process items that game servers add
- Operations tools that remove stale items without joining a server

## Differences from the Engine API

In addition to the [differences that apply to all data structures](index.md#differences-from-the-engine-api), queues have the following differences:

- **No size operation**: Open Cloud has no equivalent of `Class.MemoryStoreQueue:GetSizeAsync()`. You can't get the number of items in a queue through Open Cloud.

- **No waiting for items**: `Class.MemoryStoreQueue:ReadAsync()` can wait for items to arrive with `waitTimeout`. The Open Cloud Read operation returns right away. If no items are available, it returns `404`.

- **Invisibility window per read**: In the Engine API, you set the invisibility timeout once when you call `Class.MemoryStoreService:GetQueue()`. In Open Cloud, you set `invisibilityWindow` on each Read request. Both default to 30 seconds.

- **Discard instead of remove**: Read returns a read ID. To remove the items you read, pass that ID to Discard, the same way you pass it to `Class.MemoryStoreQueue:RemoveAsync()`.

## Endpoints

All queue endpoints share the following base URL:

```text
https://apis.roblox.com/cloud/v2/universes/{universe_id}/memory-store/queues/{queue_id}
```

| Operation     | Method and path       | Scope                        |
| ------------- | --------------------- | ---------------------------- |
| Create item   | `POST /items`         | `memory-store.queue:add`     |
| Read items    | `GET /items:read`     | `memory-store.queue:dequeue` |
| Discard items | `POST /items:discard` | `memory-store.queue:discard` |

## Items

Each queue item has the following fields:

| Field        | Description                                                                                                                                                                                     |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `path`       | The resource path of the item. Output only.                                                                                                                                                     |
| `data`       | The item value. Any JSON value except `null`: a number, string, boolean, object, or array. The size limit is 32 KB.                                                                             |
| `priority`   | A number that sets the position of the item. Items with a higher priority are closer to the front of the queue. Items with the same priority keep the order you added them in. Defaults to `0`. |
| `ttl`        | The time to live, such as `"300s"`. Optional. Must be greater than zero and at most `3888000s` (45 days), which is also the default. Input only.                                                |
| `expireTime` | The time the item expires, as an RFC 3339 timestamp. Output only.                                                                                                                               |

## Add an item

Create adds an item to the queue. Set the shortest `ttl` that works for your game, so items you never read don't hold memory for 45 days:

```bash
curl -X POST \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/queues/Matchmaking/items" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"data": {"userId": 1234, "skill": 1500}, "priority": 1, "ttl": "300s"}'
```

The response contains the created item, including its `expireTime`.

## Read items

Read returns items from the front of the queue and hides them from other reads for the length of the invisibility window:

```bash
curl "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/queues/Matchmaking/items:read?count=10&invisibilityWindow=60s" \
  -H "x-api-key: $API_KEY"
```

```json
{
  "queueItems": [
    {
      "path": "cloud/v2/universes/123/memory-store/queues/Matchmaking/items/...",
      "data": { "userId": 1234, "skill": 1500 },
      "priority": 1,
      "expireTime": "2023-07-05T12:34:56Z"
    }
  ],
  "id": "..."
}
```

The `id` field is the read ID. Pass it to [Discard](#discard-items) after you process the items.

Read accepts the following query parameters:

- `count`: The number of items to read, from 1 to 100. Defaults to 1. Values above 100 are rejected.
- `allOrNothing`: If `true` and fewer than `count` items are available, Read returns `404` and reads no items. Defaults to `false`, which returns up to `count` items.
- `invisibilityWindow`: How long the read items stay hidden from other reads, as a whole number of seconds ending in `s`, such as `30s`. Defaults to `30s`. If you don't discard the items before the window ends, they become visible to other reads again.

If no items are available, Read returns `404`. This means the queue is empty, or other reads have hidden all of its items. It doesn't mean the request failed.

## Discard items

Discard removes the items from a previous read. Pass the read ID in the `readId` field:

```bash
curl -X POST \
  "https://apis.roblox.com/cloud/v2/universes/$UNIVERSE_ID/memory-store/queues/Matchmaking/items:discard" \
  -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"readId": "<id from Read>"}'
```

Process and discard items before the invisibility window ends. Otherwise, another reader can read and process the same items.

## Process a queue

The following scripts read up to 10 items at a time, print them, and discard them. When the queue has no visible items, they wait five seconds and try again. They retry throttled (`429`) and server error responses with exponential backoff, and time out each request well before the 60-second invisibility window ends. Each empty read still consumes a request unit, so don't poll an empty queue in a tight loop.

When [creating the API key](../../auth/api-keys.md) for this example, add the `memory-store.queue:dequeue` and `memory-store.queue:discard` scopes.

<Tabs>

  <TabItem key = "1" label="Node.js">

```javascript title="processQueue.js"
const apiKey = process.env.API_KEY;
if (!apiKey) {
  throw new Error('The API_KEY environment variable is not set.');
}

const universeId = '';
if (!universeId) {
  throw new Error('Set universeId to your universe ID.');
}
const queueId = 'Matchmaking';

const baseUrl = `https://apis.roblox.com/cloud/v2/universes/${universeId}/memory-store/queues/${queueId}`;
const headers = { 'x-api-key': apiKey };

// Retries 429 and 5xx responses with exponential backoff.
async function fetchWithRetry(url, options = {}, maxAttempts = 5) {
  for (let attempt = 1; ; attempt++) {
    const response = await fetch(url, {
      ...options,
      signal: AbortSignal.timeout(10000),
    });
    const retryable = response.status === 429 || response.status >= 500;
    if (!retryable || attempt === maxAttempts) {
      return response;
    }
    await new Promise((resolve) => setTimeout(resolve, 2 ** attempt * 1000));
  }
}

async function readItems(count) {
  const url = new URL(`${baseUrl}/items:read`);
  url.searchParams.append('count', String(count));
  url.searchParams.append('invisibilityWindow', '60s');

  const response = await fetchWithRetry(url, { headers });
  // 404 means no visible items.
  if (response.status === 404) {
    return null;
  }
  if (!response.ok) {
    throw new Error(
      `Read failed (${response.status}): ${await response.text()}`
    );
  }
  return response.json();
}

async function discardItems(readId) {
  const response = await fetchWithRetry(`${baseUrl}/items:discard`, {
    method: 'POST',
    headers: { ...headers, 'Content-Type': 'application/json' },
    body: JSON.stringify({ readId }),
  });
  if (!response.ok) {
    throw new Error(
      `Discard failed (${response.status}): ${await response.text()}`
    );
  }
}

async function main() {
  while (true) {
    const result = await readItems(10);
    if (!result) {
      await new Promise((resolve) => setTimeout(resolve, 5000));
      continue;
    }

    for (const item of result.queueItems) {
      console.log(JSON.stringify(item.data));
    }
    await discardItems(result.id);
  }
}

main();
```

To test, set the `API_KEY` environment variable and run the script:

```bash
export API_KEY=<your_key>
node processQueue.js
```

  </TabItem>

  <TabItem key = "2" label="Python">

```python title="process_queue.py"
import os
import time
import requests

api_key = str(os.environ['API_KEY'])
headers = {'x-api-key': api_key}

universe_id = ''
if not universe_id:
    raise SystemExit('Set universe_id to your universe ID.')
queue_id = 'Matchmaking'

base_url = f'https://apis.roblox.com/cloud/v2/universes/{universe_id}/memory-store/queues/{queue_id}'

# Retries 429 and 5xx responses with exponential backoff.
def request_with_retry(method, url, max_attempts=5, **kwargs):
    for attempt in range(1, max_attempts + 1):
        response = requests.request(method, url, headers=headers, timeout=10, **kwargs)
        retryable = response.status_code == 429 or response.status_code >= 500
        if not retryable or attempt == max_attempts:
            return response
        time.sleep(2 ** attempt)

def read_items(count):
    params = {'count': count, 'invisibilityWindow': '60s'}
    response = request_with_retry('GET', f'{base_url}/items:read', params=params)
    # 404 means no visible items.
    if response.status_code == 404:
        return None
    response.raise_for_status()
    return response.json()

def discard_items(read_id):
    response = request_with_retry('POST', f'{base_url}/items:discard', json={'readId': read_id})
    response.raise_for_status()

while True:
    result = read_items(10)
    if result is None:
        time.sleep(5)
        continue

    for item in result['queueItems']:
        print(item['data'])
    discard_items(result['id'])
```

To test, set the `API_KEY` environment variable, install the `requests` library, and run the script:

```bash
export API_KEY=<your_key>
pip install requests
python3 process_queue.py
```

  </TabItem>

</Tabs>

## Request units

Queue operations consume request units from your game's [request unit quota](index.md#limits-and-quotas) as follows:

| Operation     | Request units                                      |
| ------------- | -------------------------------------------------- |
| Create item   | 1                                                  |
| Read items    | 1 per returned item, or 1 if Read returns no items |
| Discard items | 1                                                  |

A queue resides on a single partition, so every request to a queue counts toward the same [per-partition limit](../../../cloud-services/memory-stores/index.md#per-partition-limits).

For rate limits and common errors, see [Limits and quotas](index.md#limits-and-quotas) and [Errors](index.md#errors).
