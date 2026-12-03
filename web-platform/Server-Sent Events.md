---
tags: [web-platform/networking, frontend/real-time]
status: growing
---

# Server-Sent Events

> One-way push, server → client, over a plain HTTP connection. `EventSource` reconnects after a dropped connection, but missed events are lost unless the server sends `id:` and replays from `Last-Event-ID`; the server owns the heartbeat and cleanup.

Here we have an example how we can setup base SSE with js.

We have to keep in mind that we should handle the connections, and usually need set up heartbeat for it. 

The server sends a number every second. Two files, no dependencies: run `node server.js` and open `http://localhost:3000`.

`server.js`

```js
const http = require("node:http");
const fs = require("node:fs");

http
  .createServer((req, res) => {
    if (req.url === "/") {
      res.writeHead(200, { "Content-Type": "text/html" });
      return fs.createReadStream(`${__dirname}/index.html`).pipe(res);
    }

    if (req.url !== "/events") return res.writeHead(404).end();

    // 1. this content type makes it SSE, and we never call res.end()
    res.writeHead(200, {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
    });

    // 2. on reconnect the browser sends the last id it received
    let n = Number(req.headers["last-event-id"] ?? 0);

    // 3. a message is "field: value" lines, ended by an empty line
    const timer = setInterval(() => {
      n += 1;
      res.write(`id: ${n}\ndata: ${n}\n\n`);
    }, 1000);

    // 4. clean up when the connection closes
    res.on("close", () => clearInterval(timer));
  })
  .listen(3000);
```

`index.html`

```html
<!doctype html>
<p id="output">waiting</p>

<script>
  const output = document.querySelector("#output");
  const es = new EventSource("/events");

  // runs for every message without an "event:" field
  es.onmessage = (event) => (output.textContent = event.data);

  // the browser retries by itself after a dropped connection
  es.onerror = () => (output.textContent = "reconnecting");
</script>
```

If a stream can stay quiet for long, also send a comment line such as `: ping\n\n` every few seconds, so proxies don't close it as idle.

## Sources

- [MDN — EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource)
