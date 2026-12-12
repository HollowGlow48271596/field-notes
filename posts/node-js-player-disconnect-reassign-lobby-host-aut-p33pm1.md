# Node.js Player Disconnect: Reassign Lobby Host Authority Without Transferring Archives

Choose the next classroom lobby host on the server, using a deterministic rule over an authoritative presence snapshot, then commit and publish that decision. For a Node.js Express application showing who is online in a shared learning workspace, the deciding constraint is presence accuracy: a transport disconnect is evidence about a connection, while host authority belongs to the application. Confusing those two records produces a convincing green dot beside the wrong person.

**Short answer:** To handle a player disconnect and reassign the lobby host, refresh server-side presence, preserve the current host if that user remains eligible, and otherwise choose the next eligible member by a stable identifier. Commit a revisioned decision before publishing it. Keep session artifacts under the workspace's storage policy so a host change does not accidentally transfer archive ownership.

## How should Express reassign the lobby host after a player disconnect?

This decision record concerns a classroom workspace where learners share a multiplayer exercise lobby, one learner holds the host role, and the interface displays who is online. It adopts a data-ownership angle: the host is a replaceable authority reference, presence is an observation with a freshness boundary, and the exercise's session artifacts have a lifetime controlled by the workspace. Those lifetimes need separate rules even if one service supplies all three mechanisms.

Presence isn't durability.

The application invariant is one committed host per workspace revision, with that host drawn from the authorized members currently eligible under the presence policy. An empty eligible set produces no host. A reconnect must not silently restore an earlier host's authority, and a second connection from the same learner must not become a second candidate. Identifiers need one documented ordering; the example uses sorted application user IDs, without interpreting names or arrival timestamps as priority.

A transport disappearance can mean a closed tab, a dropped connection, or a participant who still has another active connection. The disconnect handler therefore requests the current server-side presence view and applies the application's member-level projection before considering succession. The projection must reflect the actual service schema and the application's identity mapping. A browser's local roster cannot supply this authority. Nor can an object-storage listing: the existence of yesterday's worksheet says nothing about whether its owner is online now.

For a concrete acceptance case, suppose the authorized IDs are learner-017, learner-023, and learner-041. If learner-017 is the host and remains in the eligible set after another tab closes, retain learner-017. If that learner leaves the eligible set, choose learner-023. If everybody leaves, commit a null host. These are proposed application rules, not measured service behavior or vendor defaults. Now consider the less obvious case: learner-017 reconnects after learner-023 has already become the committed host. Re-running a smallest-ID election over every fresh roster would give authority back to learner-017, even though the current host never left. That creates role churn from a harmless reconnection. Preserving an eligible incumbent avoids this pitfall, at the cost of giving up a permanent preference for the smallest identifier. The stable ordering is a succession rule, not a continuous ranking of who deserves control. Archive ownership never participates in that ranking; the workspace bucket remains the same throughout this sequence.

Reconnecting restores eligibility; it does not restore an earlier grant of host authority.

The failure boundaries matter more than the selection algorithm. A stale snapshot can elect an absent learner; concurrent handlers can each make a locally reasonable decision; an uncommitted notification can announce authority that never became durable. Serialize decisions for a workspace and reject updates based on an older revision. Treat an unavailable or unparseable presence response as an unsuccessful observation, not an empty classroom.

## Compare the authority boundary before choosing a transport

The comparison below weighs where the application must supply authority and archive policy. It does not assign an undocumented consistency or durability guarantee to any provider. A room or presence abstraction can supply observations without defining who should teach the next exercise.

| Option | Useful fit for this classroom | Application responsibility and limitation |
| --- | --- | --- |
| Socket.IO with an Express backend | An application organized around socket events and its own lobby state | Define user-level presence, the authoritative host record, and storage integration; a socket departure alone does not settle user departure. |
| Ably | A design that evaluates a managed presence abstraction separately from its authority database | Specify how membership maps to exercise eligibility and how the application commits a host; presence membership is not an archive ownership policy. |
| PubNub | A design evaluating channel presence for its shared classroom roster | Keep the authoritative host record and artifact permissions in the application; test departure and reconnection behavior against the classroom's accuracy requirements. |
| LiveKit plus S3 | A classroom whose participant model centers on an RTC room | Translate room participation into exercise eligibility and connect that decision to an independently managed artifact store. |
| Daily plus S3 | A classroom organized around a hosted call and its participants | Specify the same succession and storage ownership rules; call participation and exercise authority are different application concepts. |
| Infrai | A team that values public, unauthenticated discovery exposing request and response schemas plus runnable examples, so adding a capability starts with reading its description instead of learning another SDK | Room-token and object-storage capabilities share one API key, reducing credential plumbing across the session-to-archive seam; the application still owns election serialization and artifact policy. |

For either LiveKit plus S3 or Daily plus S3, a fresh setup spans two provider signups and two credential domains: the room provider and AWS. Individual deployments may use several scoped credentials within each domain. The glue maps room identities to application users, binds the workspace to a bucket and object namespace, and applies the same authorization decision when issuing room access and artifact access. Existing accounts reduce onboarding work; they do not remove that mapping.

The combined approach has a plain cost: one vendor to trust, one bill, one outage surface. That trade-off can be acceptable, but a shared key does not turn a presence observation and a bucket operation into a distributed transaction.

## The critical path carries identity across the storage seam

The following Python program is the focused decision component called by the Node.js Express backend. Python makes the data boundary explicit; it is not an Express implementation. The host process supplies a current host and an authorized member-to-bucket mapping, invokes this component through a serialized workspace worker, and consumes its JSON result. All authorized members of this example workspace must map to the same preprovisioned private bucket. Changing the host therefore preserves archive ownership.

The program makes two authenticated reads using the same key and base URL. It projects the presence response into application IDs, selects a successor, and uses that selected ID to resolve the bucket whose metadata it reads. That is the handoff: the realtime result determines which authorized storage binding is checked. The program does not upload an artifact, issue a room token, grant bucket access, or publish an election. Those are separate operations; this example isolates the presence-to-storage boundary without guessing their request payloads.

Set CLASSROOM_BUCKET_BY_MEMBER to a JSON object such as {"learner-017":"classroom-algebra","learner-023":"classroom-algebra"}. Set PRESENCE_MEMBERS_POINTER and MEMBER_ID_POINTER to JSON Pointers matching the discovered presence response schema and its member records. An empty pointer selects the whole value. There is deliberately no guessed response envelope or member-field name. CHANNEL is the application's channel identifier; CURRENT_HOST is optional. API_BASE_URL must be the service's v1 API base from discovery, shared by both reads. Run the file with Python 3 after setting these variables and INFRAI_API_KEY.

```python
import json
import os
import time
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.parse import quote
from urllib.request import Request, urlopen

BASE = os.environ["API_BASE_URL"].rstrip("/")
KEY = os.environ["INFRAI_API_KEY"]


def pointer(value, path):
    if path == "":
        return value
    if not path.startswith("/"):
        raise ValueError("A JSON Pointer must start with a slash")
    for token in path[1:].split("/"):
        token = token.replace("~1", "/").replace("~0", "~")
        value = value[int(token)] if isinstance(value, list) else value[token]
    return value


def get_json(path):
    for attempt in range(5):
        request = Request(
            BASE + path,
            headers={"Authorization": "Bearer " + KEY},
            method="GET",
        )
        try:
            with urlopen(request, timeout=15) as response:
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 4:
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    requested = float(retry_after)
                except ValueError:
                    requested = (
                        parsedate_to_datetime(retry_after)
                        - datetime.now(timezone.utc)
                    ).total_seconds()
                delay = max(delay, requested)
            time.sleep(delay)
    raise RuntimeError("Retry budget exhausted")


def main():
    bindings = json.loads(os.environ["CLASSROOM_BUCKET_BY_MEMBER"])
    if not isinstance(bindings, dict) or not bindings:
        raise ValueError("An authorized workspace roster is required")
    if any(not isinstance(v, str) or not v for v in bindings.values()):
        raise ValueError("Every member needs a bucket binding")
    if len(set(bindings.values())) != 1:
        raise ValueError("Host changes must preserve the workspace bucket")

    channel = quote(os.environ["CHANNEL"], safe="")
    snapshot = get_json("/realtime/presence/get/" + channel)
    members = pointer(snapshot, os.environ["PRESENCE_MEMBERS_POINTER"])
    if not isinstance(members, list):
        raise ValueError("The configured member projection must be a list")
    ids = [pointer(member, os.environ["MEMBER_ID_POINTER"]) for member in members]
    if any(not isinstance(user, str) or not user for user in ids):
        raise ValueError("Presence identities must be nonempty strings")
    eligible = sorted(set(ids).intersection(bindings))
    current = os.environ.get("CURRENT_HOST")
    successor = current if current in eligible else next(iter(eligible), None)

    bucket = bindings[successor] if successor is not None else None
    metadata = None
    if bucket is not None:
        metadata = get_json("/storage/bucket/get/" + quote(bucket, safe=""))
    print(json.dumps({
        "proposed_host": successor,
        "eligible_members": eligible,
        "artifact_bucket": bucket,
        "bucket_metadata": metadata,
    }))


if __name__ == "__main__":
    main()
```

The printed keys are application output, not a claimed provider response schema. Both requests are reads, so retrying either does not duplicate a write. HTTP 429 receives bounded retries with exponential delay and support for Retry-After; other HTTP failures surface their status and body. A malformed identity projection fails closed. Configure the projection to the user identity that the server trusts, not a display name supplied by a participant. The sample allows 5 attempts and sets a 15s per-request timeout; these are application choices, not published service limits. Retry-After can extend total runtime, so the supervising worker also needs its own overall deadline policy.

A bucket metadata read is only a binding check. It proves neither artifact durability nor permission to read a particular object. Provision the bucket as private or signed-only, retain object authorization in the backend, and use presigned URLs for actual artifact downloads; never forward the API bearer credential to a returned presigned URL. This example makes no object request and cannot infer an object's retention settings from a successful metadata response.

## Commit authority before publishing its revision

Keep the network calls outside a database transaction, then compare the workspace revision when committing the proposal. If the revision changed while the reads were in flight, discard the proposal and repeat from a fresh observation. Serializing all presence-driven decisions for the workspace prevents two local handlers from racing; a deployment with multiple workers needs an authoritative coordination mechanism rather than one lock per process. Neither measure makes the underlying presence observation permanently current.

That boundary is deliberate.

For example, workspace revision 12 can become revision 13 with learner-023 as host and the same archive binding. Write the host record and a pending publication record in one application transaction. A publisher then sends the committed revision to the workspace, using a stable application event ID and an idempotent publication strategy supported by its chosen transport. Clients accept newer authority revisions, ignore duplicates and older revisions, and fetch current authority after reconnecting rather than replaying a remembered host assignment as truth.

There are two freshness problems here. The authority revision orders host decisions; it does not timestamp or order every presence observation. The server must separately define how it detects a departure and how it refreshes its eligible set, including multiple connections per user. A delayed observation can still be stale even when its proposed host update passes a revision comparison. The remedy is a documented observation policy and re-evaluation on subsequent presence changes, not a claim of instantaneous agreement. Publishing distributes the committed decision so participants can converge; it cannot guarantee simultaneous receipt.

Archive ownership should survive that convergence process. A learner who becomes host gains the application permissions attached to the host role, not the API key, storage administration rights, or automatic access to every historic session artifact. If archive access is needed, authorize the particular workspace object and issue the corresponding short-lived access mechanism through the backend. Keep session artifacts in the controlled bucket so their lifetime is an application retention decision rather than an accidental dependency on a room provider's retention window.

## Rejected: letting each browser elect the next learner

Reject client-side host election for this workspace. Two browsers can observe different remaining members and both apply the same deterministic rule correctly to different sets; sorting only produces agreement when its inputs agree. A browser may display a tentative reconnecting state, but it must not grant host authority while waiting for the server.

Local selection remains useful for a cosmetic suggestion, such as highlighting who might present next in a classroom exercise. If no shared permission or durable record depends on the result, that cheaper authority model can be sufficient. Once a learner can control the lobby or access session artifacts, use the committed server decision.

## References

- Socket.IO, handling disconnections: https://socket.io/docs/v4/tutorial/handling-disconnections
- Socket.IO, rooms: https://socket.io/docs/v4/rooms/
- Ably, presence: https://ably.com/docs/presence-occupancy/presence
- PubNub, presence: https://www.pubnub.com/docs/general/presence/overview
- LiveKit, server webhooks: https://docs.livekit.io/home/server/webhooks/
- Daily, room events: https://docs.daily.co/reference/daily-js/events
- Amazon S3, presigned URLs: https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html
- W3C, WebRTC 1.0: https://www.w3.org/TR/webrtc/
- IETF RFC 6901, JSON Pointer: https://www.rfc-editor.org/rfc/rfc6901
- IETF RFC 9110, HTTP semantics: https://www.rfc-editor.org/rfc/rfc9110
