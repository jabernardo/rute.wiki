# Rute Server

## Initializing Server

```ts
import { Rute, Request, Response, Middleware, Next, HTTP } from "../mod.ts";

const app: Rute = new Rute();
```
## Static Server

After initializing an instance of the Rute server, you could serve files by providing specific paths. Note, only specific paths are served and not via the recursive method in order to lessen the process of finding paths.

```ts
app.static("./public");
```

## use Middlewares
Adding a middleware to application-level middleware registry.

```ts
app.use(async (req: Request, res: Response, n: Next) => {
  console.log("[begin] middleware");
  await n();
  console.log("[end] middleware");
});

```

