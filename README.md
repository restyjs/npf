# npf (archived)

> **This repository is archived and no longer maintained.**

`npf` was a 2022 experiment combining Node.js, Fastify, Prisma and TypeScript decorators (via `typedi`).
It never went past a prototype.

The ideas explored here (decorator-based controllers on a fast, modern HTTP core) live on in
[resty](https://github.com/restyjs/resty), where a v3 prototype is being built on standard
TC39 decorators and a web-standard Request/Response core.

If you need something production-ready today, consider:

- [Fastify](https://fastify.dev) for a fast, plugin-based Node.js server
- [Hono](https://hono.dev) for a small, web-standard framework that runs on Node, Bun, Deno and edge runtimes
- [NestJS](https://nestjs.com) for a full decorator-based framework with dependency injection

The code is left here for reference under the MIT license.
