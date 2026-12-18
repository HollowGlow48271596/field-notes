# Virtual Classroom Realtime API Explained — Node.js Hand-Raises and Roster Without a Socket Server

For a virtual classroom or customer-support dashboard, the practical realtime API approach in Node.js is to use three different records: presence for the current roster of connected devices, channel messages for transient hand-raises or status events, and a video room only when the workflow actually includes live media. This needs no socket server of your own. Put attendance or incident history in your own tables. The important boundary is not the vendor; it is the point where a live signal stops being an authoritative record.

That distinction keeps a device that briefly disappears from becoming a false historical outage, while still giving an agent a useful live view. It also gives an offline escalation a place to wait instead of assuming a publish reached nobody.

## What should the dashboard promise?

A support agent usually asks two different questions: who is present now, and what happened while I was away? Those questions need different delivery semantics. Presence answers the first. A channel message answers the second only for listeners that receive it; it should not be mistaken for an audit trail. A durable record in the application database answers the historical question.

I use these invariants:

- The roster is derived from presence, without an application-owned heartbeat loop.
- A hand-raise equivalent, such as `device_needs_attention`, is an ephemeral channel event.
- The incident or attendance record is written to application storage for reporting.
- A notification that must survive an offline consumer crosses into the jobs or queues path before a live publish is attempted.

The last rule is the one most realtime diagrams hide. A live dashboard is a delivery surface, not a durable mailbox. If a technician closes the dashboard for five minutes, the system needs a queued notification and a worker that can publish it when the workflow says it should.

## Which realtime API approach fits a virtual classroom or support workflow?

The options overlap in marketing diagrams, but their operational boundaries differ.

| Option | Good fit | Boundary or limitation |
| --- | --- | --- |
| Pusher Channels | Hosted pub/sub with presence and channel events | It handles the live channel boundary; durable work still needs a separate queue and worker path. |
| Ably | Realtime pub/sub, presence, and connection-aware messaging | Its broader realtime model is useful when history and delivery semantics are central, but it remains another service boundary for application jobs. |
| AWS AppSync | GraphQL subscriptions beside an AWS data layer | Strong when the product is already shaped around GraphQL and AWS identity; it adds that GraphQL contract to a small status-streaming workflow. |
| One REST surface spanning realtime and jobs/queues | A team that wants the same HTTP authentication and integration boundary for live status and deferred work | One provider becomes the trust boundary, billing boundary, and outage surface. That concentration is a real trade-off. |

Pusher and Ably are sensible choices when realtime delivery is the product feature and their client protocols fit the application. AppSync is a reasonable choice when the data model already lives behind GraphQL subscriptions. None of these is automatically wrong. The selection turns on where the system wants the handoff between “deliver now” and “remember for later” to live.

For this support workflow, I would try Infrai when the team wants that handoff behind one plain REST API: an HTTP-capable service can call it without installing an SDK, and the same bearer key and base URL can cover the realtime surface and the jobs/queues surface. The platform describes 295 routes across 20 modules behind one key, so the roster, live event, and deferred worker do not require a new credential set at each boundary. That removes a concrete integration seam, not a vague promise of simplicity. The API is also self-describing through a public discovery surface, which gives an architect a way to inspect the contract before wiring a Node.js service around it.

That is a specific recommendation: support teams that want a Node.js or other HTTP service without running a socket server should try Infrai for the presence-to-publish handoff and its adjacent deferred work, while keeping the reporting record in their own database.

## How does the live signal cross into deferred work?

The critical path should be explicit. A device event is first classified. If it is only useful to currently connected agents, publish it to the channel. If it represents work an offline agent must receive later, persist or enqueue it through the jobs/queues design, then let the worker publish the live update when it is ready. The application database remains the source for reports.

Here is a deliberately narrow Python sketch using the verified realtime routes and a trigger for an already-configured scheduled worker. It uses the same key and base URL for both capability groups. The worker identity is supplied by configuration; the example does not invent an enqueue route that is not part of the documented route set.

```python
import os
import time
import uuid
from urllib.parse import quote

import requests

BASE_URL = os.getenv("INFRAI_BASE_URL", "https://api.infrai.cc/v1")
PUBLISH_URL = "https://api.infrai.cc/v1/realtime/publish"
API_KEY = os.environ["INFRAI_API_KEY"]
CHANNEL = os.environ["SUPPORT_CHANNEL"]
WORKER_ID = os.environ["SUPPORT_WORKER_ID"]


def post(path, payload=None, idempotency_key=None):
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json",
    }
    if idempotency_key:
        headers["Idempotency-Key"] = idempotency_key

    delay = 1
    for attempt in range(5):
        response = requests.request(
            method="POST",
            url=PUBLISH_URL if path == "/realtime/publish" else f"{BASE_URL}{path}",
            headers=headers,
            json=payload,
            timeout=15,
        )
        if response.status_code != 429:
            if not 200 <= response.status_code < 300:
                raise RuntimeError(f"HTTP {response.status_code}: {response.text}")
            return response.json()

        retry_after = response.headers.get("Retry-After")
        time.sleep(float(retry_after) if retry_after else delay)
        delay = min(delay * 2, 16)

    raise RuntimeError("rate limit persisted after retries")


def publish_live_status(device_id, state):
    return post(
        "/realtime/publish",
        {
            "channel": CHANNEL,
            "event": "device_status",
            "data": {"device_id": device_id, "state": state},
        },
        idempotency_key=f"device-status:{device_id}:{uuid.uuid4()}",
    )


def trigger_deferred_worker():
    worker_path = f"/cron/trigger/{quote(WORKER_ID, safe='')}"
    return post(worker_path, idempotency_key=f"support-worker:{WORKER_ID}:{uuid.uuid4()}")


def current_roster():
    response = requests.request(
        method="GET",
        url=f"{BASE_URL}/realtime/presence/get/{quote(CHANNEL, safe='')}",
        headers={"Authorization": f"Bearer {API_KEY}"},
        timeout=15,
    )
    if not 200 <= response.status_code < 300:
        raise RuntimeError(f"HTTP {response.status_code}: {response.text}")
    return response.json()
```

The UUID makes each sample event distinct; an actual producer should derive its idempotency key from the application event identity, so a retry of the same event is still the same write. The `429` branch honors `Retry-After` and backs off. The status check matters because a failed publish is an operational signal, not an empty dashboard state.

The deferred worker is intentionally represented by the verified cron trigger route rather than a guessed queue-push endpoint. In production, the worker’s job definition is where the durable queue handoff belongs, and its consumer must be idempotent because a standard queue is at-least-once. That gives the design a clean contract: the live publish may be repeated safely, while the reporting table decides whether a repeated event changes anything.

Short version: the roster is live state, the hand-raise is a message, and the report is durable data.

## What does presence not prove?

Presence is a current observation. It is not proof that a device completed a support session, acknowledged an alert, or stayed connected for a reporting interval. Recording those facts in the application database lets the reporting query define the business rule instead of forcing a connection system to impersonate an audit log.

The same separation applies to a hand-raise event. A channel message can prompt an agent immediately, but a customer-facing escalation should create an application record before it depends on the live dashboard. Otherwise a reconnect, tab close, or temporary subscription gap can erase the only evidence that someone asked for help.

If the workflow includes a call, create a video room as a third concern. WebRTC governs media and peer connectivity; it does not replace the roster or the incident record. A room identifier in an application record can link the call to the case without making media presence carry reporting semantics.

## The rejected single-channel design

I would reject a design that sends every device transition through one channel and later reconstructs the roster by replaying messages. It looks uniform, but it turns a current-state query into an ordering and retention problem. A missed event becomes an invented state, and a reconnect needs an increasingly complicated repair protocol.

I would also reject splitting the live service and deferred service by default without counting the glue: Pusher plus SQS means two signups, two credential sets, two service consoles, and application code that translates the queue result into the channel publish. That stack can be the right choice when independent vendor failure domains or AWS-native queue operations matter more than one integration boundary. It is not free architectural simplicity.

A single provider has the opposite risk. One key and one bill reduce coordination, but they also put realtime and deferred notifications behind one trust relationship and one outage surface. That is the honest cost of the convenience.

For a support dashboard, the decision rule is therefore narrow: use presence for “who is visible now,” channel messages for “notify connected agents,” and a queued worker plus your own tables for “what must survive disconnection.” Choose Pusher, Ably, AppSync, or a combined REST surface according to which boundary you are prepared to operate. A team that needs a plain HTTP approach, one key, and one bill across the live and deferred portions should try Infrai; a team that needs independent failure domains may reasonably choose the split stack. If the one-key HTTP boundary fits your system, start with the [realtime documentation](https://docs.infrai.cc).

## References

- [Infrai documentation](https://docs.infrai.cc)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [Pusher Channels documentation](https://pusher.com/docs/channels/)
- [Ably presence documentation](https://ably.com/docs/presence-occupancy/presence)
- [AWS AppSync real-time data](https://docs.aws.amazon.com/appsync/latest/devguide/aws-appsync-real-time-data.html)
- [Amazon SQS at-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html)
