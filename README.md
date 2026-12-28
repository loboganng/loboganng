# Wolfgang Neves

**Backend & AI Developer** · agentic coding · TypeScript, NestJS, Java/Spring

I build backend systems and LLM-powered tools, and I build them with coding agents. My daily work runs through Claude Code under rules, git hooks and skills I wrote, so the agents plan before they change anything, run the tests and open a pull request for me to review.

The public work below covers REST APIs with Clean Architecture and DDD, and an LLM agent with tools, retrieval and an eval harness. My larger projects are private, and I describe them further down.

Native-level English and Portuguese · Brazilian and German citizen (EU work rights) · based in Brazil

[LinkedIn](https://www.linkedin.com/in/wolfgang-neves/) · [Website](https://www.wolfneves.dev/)

## Selected work

- **[translation-review-agent](https://github.com/loboganng/translation-review-agent)**: LLM agent API that reviews Portuguese to English translations of safety and mining documents. The model calls three tools (hybrid RAG over a glossary, a deterministic number and unit check, a false-friend lookup) and returns schema-validated findings. It ships with an eval harness that compares LLM-only, LLM + RAG and the full agent on 33 hand-written cases. *TypeScript, NestJS, PostgreSQL + pgvector, Zod, Vitest.*
- **[Nest-Clean](https://github.com/loboganng/Nest-Clean)**: A DDD forum served over HTTP with NestJS. The domain layer imports nothing from NestJS or Prisma, and a lint rule enforces that. RS256 JWT authentication, with unit and end-to-end tests running in GitHub Actions. *NestJS, Prisma, PostgreSQL, Vitest.*
- **[ForumDDD](https://github.com/loboganng/ForumDDD)**: The domain behind Nest-Clean. 18 use cases across two bounded contexts, with domain events and functional error handling. *TypeScript, Vitest.*
- **[VacancyManager](https://github.com/loboganng/VacancyManager)**: Job-board API where companies post vacancies and candidates apply. Each user type signs in with its own JWT secret. Unit and integration tests run in GitHub Actions, and the API is documented with OpenAPI. *Java 17, Spring Boot, Spring Security, PostgreSQL.*

## Private work

These repositories are private, so there is no code to link. I am glad to walk through any of them on a call.

- **Prospector**: Lead-research platform I use for my own client outreach. It finds local businesses with a concrete reason to buy and drafts the first message with an LLM. Sending is held back by rate limits, a do-not-contact list and a human approval queue. *Python, Django, PostgreSQL.*
- **Agent configuration**: One set of rules, git hooks and skills shared by every coding agent I use. The hooks block pushes to main, non-standard commit messages and leaked secrets, whichever agent made the commit.
- **Self-hosted agents**: AI agents running in Docker on a home server, isolated from my personal accounts.
- **Systems for small businesses**: Booking, storefront and automation work for local clients. Two public demos: a [salon booking system](https://www.wolfneves.dev/demo/agenda/) with fictional data, and [ConnectarES](https://connectares.vercel.app/), an MVP that connects companies with social projects.

## For fun

- **[Bolada](https://github.com/loboganng/Bolada)**: A 3D drop-and-merge browser game. Three.js rendering, a custom 2D circle physics engine, procedural textures baked in web workers and a daily challenge seeded by the date. *JavaScript, Three.js.*

## Stack

- **Backend:** TypeScript, Node.js, NestJS, Express, Java, Spring Boot, Python, Django
- **Data:** PostgreSQL, pgvector, Prisma, Knex, MySQL
- **AI:** LLM agents with tool calling, RAG, evals, structured outputs, MCP, Claude Code
- **Tooling:** Docker, GitHub Actions, Vitest, Jest, JUnit
