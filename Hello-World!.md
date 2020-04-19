## A Hello World Application

```ts

import { Rute, Request, Response } from "https://raw.githubusercontent.com/jabernardo/rute/master/mod.ts";

const app: Rute = new Rute();

app.get("/", (req: Request, res: Response) => {
  res.set({"message": "Hello World!"});
});

app.listen({ port: 8000 });

```
