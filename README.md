# CORS Proxy

A dead simple CORS proxy using Hono and Bun

```ts
import { Hono } from "hono";
import { proxy } from "hono/proxy";
import { cors } from "hono/cors";

const app = new Hono();

app.use(cors());

app.get("/", (c) => {
	const url = c.req.query("url");
	if (!url) {
		return c.json({ error: "Please pass a url with the ?url= query" }, 400);
	}
	return proxy(url);
});

export default {
	port: 3333,
	fetch: app.fetch,
};
```

Run with `bun start` and request a URL from a client like so:

```bash
curl http://localhost:3333?url=https://example.com
```
