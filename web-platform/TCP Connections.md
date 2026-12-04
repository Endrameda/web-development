---
tags:
  - web-platform/networking
status: growing
---

# TCP Connections

> TCP gives an ordered, reliable byte stream that is costly to open, so servers reuse and pool connections; every hop needs timeouts, and the side sending requests should give up an idle connection first.

## When to reach for it

Random 502s or `ECONNRESET`, time lost to repeated handshakes, or requests waiting for a free database connection.

## How

**What TCP gives you.** The network can lose, duplicate or reorder packets. TCP numbers the bytes and resends lost ones, so your program reads them complete and in order.

**It is a stream, not messages.** Two writes can arrive as one read, or one write as several. The protocol on top has to mark where a message ends. HTTP/1.1 does it with `Content-Length` or chunked encoding.

**Why connections are reused.** Opening one costs a round trip, plus another for TLS, and it starts slowly. So after a response the connection stays open for the next request. This is HTTP keep-alive. TCP keepalive is a different thing: small probes that check the other side is still there.

**Connection pool.** A fixed set of open connections that requests borrow and return, typical for databases. With a pool of 10, the 11th concurrent query waits. From outside this looks like a slow database, though the query itself may be fast.

**The classic 502.** Node behind an AWS load balancer (ALB):

1. Node closes idle connections after 5 s (`server.keepAliveTimeout` default).
2. The ALB keeps idle connections for 60 s by default and reuses them.
3. The ALB sends a request just as Node closes that connection.
4. Node never handles it, and the client gets a 502.

The fix is to make the side that receives requests wait longer than the side that sends them:

```ts
const server = app.listen(3000);
server.keepAliveTimeout = 65_000; // longer than the ALB's 60 s
server.headersTimeout = 66_000;
```

## Gotchas

- **Long keep-alive has a price.** Fewer handshakes, but more idle sockets, and new instances get little traffic while old connections live on.
- **A timeout doesn't mean nothing happened.** The server may have done the work and only the response got lost. See idempotency in [HTTP Semantics](HTTP%20Semantics.md).
- **A new connection per outgoing call can run out of ports.** The side that closes first keeps the port reserved for a while (`TIME_WAIT`). Reuse connections.

## Sources

- [RFC 9293 — TCP](https://www.rfc-editor.org/rfc/rfc9293.html)
- [Node.js — server.keepAliveTimeout](https://nodejs.org/api/http.html#serverkeepalivetimeout)
- [AWS — ALB connection idle timeout](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html)
- [AWS — Troubleshoot ALB 502 errors](https://repost.aws/knowledge-center/elb-alb-troubleshoot-502-errors)
- The `headersTimeout` value is common practice, not a documented requirement.
- Related: [Request Lifecycle](Request%20Lifecycle.md), [HTTP Versions](HTTP%20Versions.md)
