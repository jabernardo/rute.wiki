# Rute Server

## Initializing Server

```ts
import { Server, Request, Response, Middleware, Next, HTTP } from "../mod.ts";

const app: Server = new Server();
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

## Routing

### Basic route 
```ts
app.all("/", async (req: Request, res: Response) => {
// ...todo
});
```

```ts
app.all("/about", async (req: Request, res: Response) => {
// ...todo
});
```

### Patterns

```ts
app.all("/categories/{category}", async (req: Request, res: Response) => {
  res.set(`Showing results for ${ req.params("category") }...`);
});
```

All url arguments value could be found on request object params function. 


### Using RegExp for routes

```ts
app.all("/categories/{category}/pages/{page:([0-9]+)}", (req: Request, res: Response) => {
  res.set(`Showing ${ req.params("category") }, Page ${ req.params("page") }`);
});
```

