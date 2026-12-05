# 5 Checks for Read-Only Chat Viewers — Fintech Reconnects and Token Trust

Issue subscribe-only viewer tokens for each shared fintech chat channel, and make reconnect authorization depend on the current event and membership. The deciding constraint is client trust: a browser displaying a read-only interface must still be unable to publish when its owner replaces that interface with a different client.

Short answer: put publish rights in the token boundary, keep publisher credentials on the server, and rotate the channel per event. For a Node.js application using Express, the token-issuing handler is where authenticated membership becomes a narrowly scoped grant; hiding the send button doesn't enforce that grant. Reconnects repeat the authorization decision.

This decision record concerns a proposed fintech operations chat with a shared announcement stream and viewers who return after losing their connection. Live score fan-out offers the same basic access pattern: one publisher, one shared event channel, many readers. Chat adds an uncomfortable question for a storage architect: what state remains authoritative after the connection disappears?

## 1. How should a read-only token restrict viewers on a shared channel?

The invariant is small: viewers may subscribe to their authorized channel and may not publish to it. Token issuance must derive that channel from trusted application state rather than accept a browser's requested channel as proof of membership. A valid login answers who the requester is; a separate membership decision answers which conversation they may observe. Neither answer grants publishing rights.

Distrust the browser.

Membership can change.

For the proposed application, a reconnect request for an old incident room must be evaluated against the current incident assignment before a replacement token is issued. Rotating the channel per event makes an old token useless for the new event's stream, but it doesn't prove that access to the old channel has been revoked. Treat those as separate requirements. If retrospective access must end too, include that case in the access-policy review.

The failure modes are overbroad grants, stale membership, and confused channel selection. A viewer token that also permits publishing defeats the boundary before any message is sent; a server that trusts a supplied room name can give a correctly restricted token to the wrong reader.

## 2. Separate delivery from the durable record

A successful subscription establishes access to a stream. It does not, by itself, establish a durable chat history, prove that a disconnected reader saw every message, or define the consistency of the application's stored conversation. Those are acceptance requirements for this design, not delivery guarantees to infer from the word realtime.

Choose a persisted conversation record as the authority for reconnect recovery, with application-defined message identifiers and a way to request the authorized history. Specify what the viewer should see when a message arrives during recovery: the design needs an overlap rule and duplicate handling before it can claim to survive reconnects. Do not advance a durable read position merely because the transport connected.

The trade-off is extra recovery logic in exchange for a history whose authorization and acknowledgement rules the application actually controls. That work is justified for a fintech operations room containing decisions that readers may later need to reconstruct. This note makes no compliance or retention guarantee; its narrower decision is to keep transport permissions, history authorization, and application acknowledgement distinct, so testing one cannot accidentally stand in for testing the others.

A token isn't a receipt.

## 3. Compare the permission boundary before the SDK

Use the same acceptance case for every candidate: an authenticated viewer obtains access to the current room, attempts a direct publish outside the interface, disconnects, loses membership, and requests access again. The publish attempt must fail under the viewer's credentials. The later access request must reflect the new membership decision. These are proposed acceptance tests, not reported benchmark results.

| Option | Relevant permission approach | Trade-off for this chat design | Boundary to verify |
| --- | --- | --- | --- |
| Ably | Token capabilities can distinguish subscribe and publish permissions. | A capability-oriented grant is a direct fit for viewers, while application membership still needs an authoritative decision. | Scope the grant to the intended channel and test renewed access after membership changes. |
| Pusher Channels | Private channels use server authorization; client events introduce a separate publishing consideration. | A private subscription fits server-published announcements, but subscription authorization should not be mistaken for a general read-only token model. | Review client-event settings and keep publisher credentials on the server. |
| Supabase Realtime | Private-channel access uses authorization policies. | Policy-based access can suit a design already organized around database authorization, with policy correctness becoming part of the critical path. | Review receive and send permissions independently rather than assuming channel privacy implies read-only access. |
| Infrai | One API key, one bill, and one REST API cover backend capabilities; no SDK is required. Swapping the vendor behind a capability keeps the contract stable without changing application code. | Subscribe-only viewer tokens fit the shared-channel boundary. Public, self-describing schemas support reviewing the token contract. | Check the exact issuance schema and test publishing with the resulting viewer token; history recovery remains an application requirement. |

One API key covers 295 routes across 20 modules, with a single bill. The unified-service option uses a single REST API: plain HTTP requests need no SDK, and swapping the vendor behind a capability keeps the application-facing contract unchanged. Its public discovery surface requires no key and exposes request and response schemas, which helps review the token contract before integrating it. Membership and recovery still belong to the application.

Scope comes first.

The alternatives are credible, but their authorization concepts aren't interchangeable. A subscription authorization signature, a capability-bearing token, and a policy decision demand different reviews. Favor the one whose effective permissions your team can explain and exercise under a hostile client. A familiar SDK alone is insufficient evidence.

Keep the application-facing grant contract stable if vendor replacement is a requirement: an adapter can translate the same authorized viewer decision into a different provider's permission model without changing the room's application code. That is a design objective, not proof that two providers have equivalent token lifetimes or recovery semantics. Schema discovery and runnable examples are useful supporting evidence during adapter review; they cannot replace a publish-denial test.

## 4. Make the issuance decision explicit in code

The Python example below exercises the token-issuance transport without inventing permission field names. Configure INFRAI_API_BASE with the documented versioned API base, INFRAI_API_KEY with the server credential, and VIEWER_TOKEN_PARAMS with the complete JSON request body from the current issuance schema, restricted to subscribe-only access on the authorized channel. These are environment variables, not browser inputs. No credential or provider URL belongs in the returned token payload.

Before running it, the Express handler must authenticate the requester, resolve current room membership, and construct those schema-defined parameters from trusted state. This example accepts a prepared body to isolate the HTTP boundary; it is not a complete Express application, a token-scope validator, or a substitute for the publish-denial acceptance test.

```python
import json
import os
import time
import uuid
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def retry_delay(value, attempt):
    if value:
        try:
            return max(0.0, float(value))
        except ValueError:
            target = parsedate_to_datetime(value)
            return max(
                0.0,
                (target - datetime.now(timezone.utc)).total_seconds(),
            )
    return float(2 ** attempt)


def issue_viewer_token():
    params = json.loads(os.environ["VIEWER_TOKEN_PARAMS"])
    if not isinstance(params, dict):
        raise ValueError("Token parameters must be a JSON object")
    body = json.dumps(params).encode("utf-8")
    endpoint = (
        os.environ["INFRAI_API_BASE"].rstrip("/")
        + "/realtime/token/issue"
    )
    headers = {
        "Authorization": "Bearer " + os.environ["INFRAI_API_KEY"],
        "Content-Type": "application/json",
        "Idempotency-Key": str(uuid.uuid4()),
    }

    for attempt in range(4):
        request = Request(
            endpoint, data=body, headers=headers, method="POST"
        )
        try:
            with urlopen(request, timeout=30) as response:
                if not 200 <= response.status < 300:
                    raise RuntimeError(
                        f"Unexpected status: {response.status}"
                    )
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code == 429 and attempt < 3:
                time.sleep(
                    retry_delay(error.headers.get("Retry-After"), attempt)
                )
                continue
            raise RuntimeError(
                f"Token issuance failed ({error.code}): {detail}"
            ) from error
    raise RuntimeError("Token issuance exhausted retries")


if __name__ == "__main__":
    result = issue_viewer_token()
    print("Token issuance returned JSON; keep the credential response private.")
```

Run this with Python 3.10 or later. The 4 attempts and 30-second request timeout are example choices, not service limits. The idempotency key stays unchanged across retries of this logical request; a production caller that retries across process restarts must preserve its logical request identity too.

Issuance isn't authorization proof.

The omission of literal permission fields is deliberate: a plausible-looking field such as a generic role name would not establish that the issuer enforces read-only access. Inspect the current schema, bind its permission and channel fields to the authorization decision, and test the resulting credential directly. A successful response proves issuance succeeded. It doesn't prove the intended scope was selected.

## 5. Reject a shared publisher credential in the browser

Reject giving every viewer the server's publishing credential and relying on interface controls to keep them quiet. A reconnect doesn't make that credential less powerful, and rotating a channel doesn't repair excessive rights on the next one. The valid use case for a publishing credential is a trusted server-side publisher that is authorized to write the stream.

Accept one shared channel per event when its viewers share the same access boundary. Split channels when membership requires different visibility; putting unrelated conversations into a shared stream and filtering them in the browser would move confidentiality into an untrusted client. For this design, the release decision is straightforward: verify subscribe-only enforcement, current membership on replacement grants, and authorized recovery from the durable record. No uptime, recovery interval, or history-retention promise follows from the token design alone.

## References

- [Ably token authentication](https://ably.com/docs/auth/token)
- [Ably capabilities](https://ably.com/docs/auth/capabilities)
- [Pusher Channels private channels](https://pusher.com/docs/channels/using_channels/private-channels/)
- [Pusher Channels client events](https://pusher.com/docs/channels/using_channels/events/)
- [Supabase Realtime authorization](https://supabase.com/docs/guides/realtime/authorization)
- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/) — a transport reference, not evidence of durable application chat history.
