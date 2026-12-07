<img src="assets/header.svg" width="100%" alt="Rafael Fujiy, Software Engineer. Tests: ships production systems end to end in TypeScript; keeps the store selling when the back office is down; never lets a late event overwrite newer data; writes the decision down before writing the code; names every test after the business rule it protects."/>

Before I wrote software, I spent two years reading 80-page public tender notices to decide whether a company could bid. Now I build the systems behind a business: the store, the back office, the queue between them, and the tests that let me change any of it on a Friday.

## What I'm building

### FATO · e-commerce for surgical instruments
<sub>private · first sale planned for December 2026</sub>

A store built from scratch, replacing a legacy back office one module at a time instead of stopping everything for a rewrite.

<img src="assets/fato-architecture.svg" width="100%" alt="Back office publishes events to RabbitMQ; the store API consumes them and serves the storefront; one PostgreSQL instance with a schema per service; Docker on a VPS behind Cloudflare."/>

- **The back office can go down and the store keeps selling.** Services talk through RabbitMQ, not direct calls; events wait in the queue until the consumer is back.
- **Queues don't guarantee order.** Every product carries a revision number, and the store only writes what is newer than what it already has.
- **~1,000 tests in the store alone.** Unit tests named after business rules, Playwright against real Postgres, RabbitMQ and mail in Docker, k6 for load, and mutation testing to check that the tests actually catch bugs.

### Radar de Licitações · the tool I wished I had
<sub>private · MVP planned for February 2027</sub>

Pulls public tenders from PNCP every day, reads the PDF notices with AI and tells a small business which ones are worth bidding on, citing the page where each answer comes from.

`Next.js` `Fastify` `PostgreSQL + pgvector` `Redis + BullMQ` `Vercel AI SDK` `Testcontainers`

## Toolbox

<img src="https://skillicons.dev/icons?i=ts,nodejs,nestjs,express,prisma,react,nextjs,astro,tailwind,postgres,redis,rabbitmq,vitest,jest,docker,githubactions,cloudflare,linux&perline=9" alt="TypeScript, Node.js, NestJS, Express, Prisma, React, Next.js, Astro, Tailwind CSS, PostgreSQL, Redis, RabbitMQ, Vitest, Jest, Docker, GitHub Actions, Cloudflare, Linux"/>

## Get in touch

[LinkedIn](https://www.linkedin.com/in/rafael-fujiy-106a65358) · [rafaelfujiysp@gmail.com](mailto:rafaelfujiysp@gmail.com) · Ribeirão Preto, Brazil
