## A Hello World Application

```ts

import { Server, Request, Response } from "https://raw.githubusercontent.com/jabernardo/rute/master/mod.ts";

const app: Server = new Server();

app.get("/", (req: Request, res: Response) => {
  res.set({"message": "Hello World!"});
});

app.listen({ port: 8000 });

```
