Here are the core skillsets required for backend focused development:

# Programming Fundamentals

Backend engineering is built on a small set of timeless concepts. Master these once and every framework becomes a different flavor of the same thing.

Core areas:

- **How the internet works**: HTTP, DNS, TCP/IP, TLS/SSL
- **Request/Response lifecycle**: routing, middleware, handlers, serialization, status codes
- **Data structures & algorithms**: arrays, objects, lists, maps, trees, sorting, searching
- **Databases**: relational (SQL/PostgreSQL) and NoSQL basics, ACID, indexing, transactions
- **APIs**: REST, JSON, OpenAPI/Swagger, gRPC, WebSockets
- **Authentication & authorization**: sessions, JWT, OAuth2, RBAC
- **Caching & performance**: cache strategies, CDNs, rate limiting
- **Security basics**: OWASP Top 10, input validation, CORS, SQL injection, XSS
- **Architecture patterns**: MVC, layered architecture, microservices, 12-Factor App
- **DevOps basics**: containers, CI/CD, observability, logging

Resources:

- [Backend Engineer Roadmap - HTTP to distributed systems](https://semicolony.dev/roadmap/backend)
- [The Backend Developer Fundamentals Guide](https://dev.to/edriso/the-backend-developer-fundamentals-guide-3j55)
- [The Ultimate Backend Developer Roadmap (2026 Edition)](https://medium.com/javarevisited/the-ultimate-backend-developer-roadmap-2026-edition-e1cd40d3e3f4)

# JavaScript Fundamentals

Node.js runs the V8 engine outside the browser, enabling JavaScript on the server. Key concepts for backend JavaScript:

- **Event loop & async programming**: callbacks, Promises, async/await, non-blocking I/O
- **Modules**: CommonJS (`require`) and ECMAScript Modules (`import`)
- **Core built-ins**: `http`, `fs`, `path`, `events`, `stream`, `buffer`
- **Error handling**: try/catch, error-first callbacks, global error handlers
- **TypeScript**: static types, interfaces, generics for larger backends

Resources:

- [Node.js Learn - Introduction to Node.js](https://nodejs.org/learn/getting-started/introduction-to-nodejs)
- [Node.js API documentation](https://nodejs.org/dist/latest/docs/api/)
- [Node.js modules - CommonJS](https://nodejs.org/docs/latest/api/modules.html)
- [Node.js modules - ECMAScript modules](https://nodejs.org/api/esm.md)
- Internal wiki: [JavaScript](https://github.com/spinningideas/resources/wiki/Javascript)

# JavaScript Libraries and Backend Frameworks (Node, Express, ORMs)

For Node.js backends, the framework choice shapes how the codebase organizes itself over time.

Popular frameworks:

- **Express**: battle-tested, largest middleware ecosystem, good for prototypes and simple APIs
- **Fastify**: high-performance, schema-based validation (JSON Schema), 3-4x faster than Express in benchmarks
- **NestJS**: TypeScript-first, opinionated, enterprise-grade with modules/controllers/services and dependency injection
- **Hono**: lightweight, edge-first, works on Cloudflare Workers and Bun
- **Encore.ts**: infrastructure-aware framework for distributed systems

Database tooling:

- **ORMs**: Prisma, TypeORM, Sequelize, Drizzle
- **Query builders**: Knex.js
- **Databases**: PostgreSQL (recommended), MySQL, SQLite, MongoDB, Redis

Resources:

- [Node.js backend tech stack 2026](https://www.webscension.co/tech-stack-for/node-backend)
- [NestJS vs Fastify vs Express comparison](https://meduzzen.com/blog/nestjs-vs-fastify-vs-express-backend-2026/)
- [Best Node.js Backend Frameworks in 2026](https://encore.dev/articles/best-nodejs-backend-frameworks)
- Internal wiki: [Node](https://github.com/spinningideas/resources/wiki/Node), [Node-ORMs](https://github.com/spinningideas/resources/wiki/Node-ORMs)

# Testing and Debugging

Backend testing should emphasize integration tests that exercise real database flows, not just mocked unit tests.

Testing layers:

- **Unit tests**: Jest, Vitest, Mocha
- **Integration tests**: run the app against a real (or test) database
- **API endpoint tests**: Supertest for HTTP assertions
- **API exploration & automation**: Postman, Insomnia, Hoppscotch, curl
- **Debugging**: Node.js `--inspect`, Chrome DevTools, VS Code debugger

Jest vs Vitest in 2026:

- **Vitest**: faster cold start, native ESM, native TypeScript via Vite, Jest-compatible API
- **Jest**: mature ecosystem, still excellent for large existing suites

Resources:

- [Test a Node.js API with Jest or Vitest](https://nodewire.net/test-nodejs-api-jest-vitest/)
- [Vitest official site](https://vitest.dev/)
- [Jest GitHub](https://github.com/jestjs/jest/)
- [Supertest & Postman API testing](https://blog.lumaiere.com/supertest-postman-api-testing-for-the-rest-of-us/)

# Version Control Systems (Git)

Git is a distributed version control system that stores snapshots of the project over time.

Key concepts:

- **Distributed VCS**: every clone is a full backup of history
- **Three states**: modified, staged, committed
- **Branching**: lightweight branches for feature work, bug fixes, experiments
- **Workflows**: GitFlow, GitHub Flow, trunk-based development
- **Collaboration**: pull/merge requests, code review, rebasing

Resources:

- [Git official documentation](https://git-scm.com/docs/git.html)
- [Pro Git book](https://git-scm.com/book/en/v2)
- [Git - About Version Control](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control.html)
- Internal wiki: [GitFlow](https://github.com/spinningideas/resources/wiki/GitFlow)

# Build Tools and Task Runners (Vite/Webpack)

For backend JavaScript/TypeScript, build tools handle transpilation, bundling, and task automation.

Tools:

- **Vite**: fast dev server, esbuild-based transpilation, primarily frontend but works for backend via `vite-node` or `vitest`
- **Webpack**: mature bundler with extensive plugin ecosystem
- **esbuild**: extremely fast Go-based bundler/transpiler
- **Turbopack/Rolldown**: Rust-based next-gen bundlers
- **Task runners**: npm scripts, `tsx`, `ts-node`, `nodemon`

Note: Backend code often runs unbundled in development (via tsx/ts-node) and is bundled for deployment.

Resources:

- [Webpack vs Vite vs esbuild comparison](https://dev.to/_d7eb1c1703182e3ce1782/webpack-vs-vite-vs-esbuild-the-2026-build-tool-comparison-3gj8)
- [JavaScript Build Tools Comparison 2026](https://reintech.io/blog/javascript-build-tools-comparison-2026)

# Developer Tools (Postman)

API developer tools are essential for designing, testing, documenting, and monitoring APIs.

Key tools:

- **Postman**: API client, collections, environments, automated tests, mock servers, monitors, Postman CLI
- **Insomnia**: cross-platform REST/GraphQL client
- **Hoppscotch**: open-source web-based API client
- **curl**: command-line tool for quick HTTP requests
- **Newman**: CLI runner for Postman collections in CI/CD

Postman features:

- Collections to organize requests
- Environments and variables for local/staging/prod
- Pre/post-request scripts and tests
- Mock servers and API documentation
- Newman/Postman CLI for CI/CD integration

Resources:

- [Postman documentation overview](https://learning.postman.com/docs/introduction/overview)
- [Postman API Platform - API test automation](https://www.postman.com/api-platform/api-test-automation/)
- [Postman API developer docs](https://learning.postman.com/docs/developer/postman-api/intro-api)

# Performance Optimization/Tuning

Most backend performance issues come from a few predictable antipatterns: unindexed queries, N+1 patterns, stateful servers, missing caching, and synchronous slow operations.

Key techniques:

- **Database indexing**: index fields you filter, sort, or join on; use EXPLAIN ANALYZE
- **Query optimization**: avoid full table scans, N+1 queries, and inefficient joins
- **Connection pooling**: manage database connections efficiently
- **Caching**: Redis, Memcached, layered caches (L1 in-process + L2 Redis)
- **Asynchronous processing**: move slow work (emails, PDFs, external APIs) to background jobs
- **Stateless design**: keep session/state in external stores (DB/cache), not server memory
- **Rate limiting**: protect APIs from abuse
- **Monitoring**: profile before optimizing, track slow queries

Resources:

- [Database Performance Tuning - Complete Guide 2026](https://www.softomatesolutions.com/blog/database-performance-tuning-guide/)
- [How to build a backend that scales](https://appwrite.io/blog/post/backend-that-scales)
- [Database Optimization - Complete Guide 2026](https://fucoder.com/database-optimization/)
- [Database Indexing for Read-Heavy Apps: 2026 Reference](https://www.digitalapplied.com/blog/database-indexing-read-heavy-apps-2026-engineering-reference)

# Continuous Integration and Deployment (Pipelines and GitHub Actions)

CI/CD automates building, testing, and deploying code changes.

Key platforms:

- **GitHub Actions**: event-driven YAML workflows, 15K+ marketplace actions, 2,000 free minutes/month
- **GitLab CI**: stage-based pipelines, built-in DevSecOps, integrated security scanning
- **CircleCI, Travis CI, Jenkins**: alternatives for various hosting setups

Common pipeline stages:

1. Lint / format check
2. Build / compile
3. Run tests (unit + integration)
4. Security/dependency scan
5. Build and push container image
6. Deploy to staging / production

Best practices:

- Pin action versions for reproducibility
- Run tests in isolation (test databases, mocked external services)
- Use secrets management for API keys and credentials
- Implement deployment environments and rollback

Resources:

- [GitLab CI vs GitHub Actions comparison](https://devops-daily.com/comparisons/gitlab-ci-vs-github-actions)
- [GitHub Actions vs GitLab CI 2026](https://www.trulycritic.com/blog/github-actions-vs-gitlab-ci-2026)
- [GitHub Actions vs GitLab CI: 2026 Comparison](https://tools.aileapers.com/articles/21-github-actions-vs-gitlab-ci.html)
- Internal wiki: [CICD](https://github.com/spinningideas/resources/wiki/CICD)

---

## Sources

This page synthesizes information from the following sources:

- Backend fundamentals and roadmaps: [Semicolony](https://semicolony.dev/roadmap/backend), [DEV Community](https://dev.to/edriso/the-backend-developer-fundamentals-guide-3j55), [Medium/Javarevisited](https://medium.com/javarevisited/the-ultimate-backend-developer-roadmap-2026-edition-e1cd40d3e3f4)
- Node.js and JavaScript: [Node.js Learn](https://nodejs.org/learn/getting-started/introduction-to-nodejs), [Node.js API docs](https://nodejs.org/dist/latest/docs/api/), [Node.js CommonJS modules](https://nodejs.org/docs/latest/api/modules.html), [Node.js ESM](https://nodejs.org/api/esm.md)
- Backend frameworks: [Webscension](https://www.webscension.co/tech-stack-for/node-backend), [Meduzzen](https://meduzzen.com/blog/nestjs-vs-fastify-vs-express-backend-2026/), [Encore](https://encore.dev/articles/best-nodejs-backend-frameworks)
- Testing: [Nodewire](https://nodewire.net/test-nodejs-api-jest-vitest/), [Vitest](https://vitest.dev/), [Jest](https://github.com/jestjs/jest/), [LumAIere](https://blog.lumaiere.com/supertest-postman-api-testing-for-the-rest-of-us/)
- Version control: [Git docs](https://git-scm.com/docs/git.html), [Pro Git](https://git-scm.com/book/en/v2)
- Build tools: [DEV Community](https://dev.to/_d7eb1c1703182e3ce1782/webpack-vs-vite-vs-esbuild-the-2026-build-tool-comparison-3gj8), [Reintech](https://reintech.io/blog/javascript-build-tools-comparison-2026)
- Developer tools: [Postman Docs](https://learning.postman.com/docs/introduction/overview), [Postman API Platform](https://www.postman.com/api-platform/api-test-automation/)
- Performance: [Softomate](https://www.softomatesolutions.com/blog/database-performance-tuning-guide/), [Appwrite](https://appwrite.io/blog/post/backend-that-scales), [FuCoder](https://fucoder.com/database-optimization/), [Digital Applied](https://www.digitalapplied.com/blog/database-indexing-read-heavy-apps-2026-engineering-reference)
- CI/CD: [DevOps Daily](https://devops-daily.com/comparisons/gitlab-ci-vs-github-actions), [Truly Critic](https://www.trulycritic.com/blog/github-actions-vs-gitlab-ci-2026), [AI Leapers](https://tools.aileapers.com/articles/21-github-actions-vs-gitlab-ci.html)