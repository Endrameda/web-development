---
tags:
  - web-platform/networking
status: growing
---

# HTTP Semantics

> Methods and status codes are a contract with clients, proxies and caches: safe means read-only, idempotent means repeating has the same intended effect, and that decides what may be retried.

## When to reach for it

Designing an endpoint, choosing a status code, or deciding whether a failed call can be sent again.

## How

HTTP methods and status codes are promises. Browsers, proxies and client libraries act on them without reading your code.

**Two properties of a method:**

- **Safe:** only reads. Calling it should change nothing you care about.
- **Idempotent:** doing it twice leaves the server in the same state as doing it once.

| Method    | Meaning                          | Safe | Idempotent     |
| --------- | -------------------------------- | ---- | -------------- |
| GET, HEAD | read                             | yes  | yes            |
| QUERY     | read, with the query in the body | yes  | yes            |
| PUT       | replace with this                | no   | yes            |
| DELETE    | remove                           | no   | yes            |
| POST      | create or run an action          | no   | no             |
| PATCH     | change part                      | no   | not guaranteed |

`PATCH {"name": "A"}` is idempotent in practice. `PATCH {"op": "increment"}` is not.

**QUERY** (RFC 10008, June 2026) is for reads whose input is too big or awkward for the URL. Until now the choice was a very long `GET` URL, or `POST`, which tells clients and caches nothing about being safe to retry.

```http
QUERY /products/search HTTP/1.1
Content-Type: application/json

{ "tags": ["new", "sale"], "maxPrice": 100 }
```

- It can be retried and cached. The cache key has to include the body.
- `Content-Type` is required: the server must reject a request without it.
- A 301 or 302 redirect does not turn it into GET. A 303 means: fetch the result with GET.

**Status codes** say who has to act: 2xx worked, 3xx look elsewhere, 4xx the caller must change something, 5xx the server side failed.

| Code | Means |
| ---- | ----- |
| 401 / 403 | I don't know who you are / I do, and you may not |
| 409 / 422 | conflicts with current state / readable but invalid |
| 429 | too many requests |
| 502 / 503 / 504 | bad answer from upstream / unavailable / upstream too slow |
| 307, 308 | redirect keeping method and body (301 and 302 may turn POST into GET) |

**Why it matters: retries.** A client sends `POST /payments` and times out. It can't know whether the payment happened, and sending it again may charge twice. An idempotency key solves this:

```http
POST /payments
Idempotency-Key: 7f9c2b1e
```

The client reuses the same key on every retry. The server saves the key with the result, and on a repeat returns the saved result without charging again. Saving the key must be atomic (a unique constraint), or two simultaneous retries both get through.

## Gotchas

- **Idempotent doesn't mean same response.** A second DELETE may return 404; the state is still "deleted".
- **QUERY is new.** Check that your server, proxy, CDN and client libraries pass it before relying on it. From a browser, a cross-origin QUERY needs a CORS preflight.
- **Nothing enforces the promises.** A GET that deletes data will be triggered by prefetchers, crawlers or retries.
- **`200` with an error in the body hides failures** from monitoring, retry logic and caches.
- **Immediate retries make an outage worse.** Wait longer each time, add randomness, and respect `Retry-After`.

## Sources

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 10008 — The HTTP QUERY Method](https://www.rfc-editor.org/rfc/rfc10008.html)
- [RFC 5789 — PATCH](https://www.rfc-editor.org/rfc/rfc5789.html)
- [IETF draft — Idempotency-Key header](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/) (a draft, not a standard)
- Related: [TCP Connections](TCP%20Connections.md), [HTTP Caching](HTTP%20Caching.md)
