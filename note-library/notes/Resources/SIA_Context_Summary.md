# AI-Assisted Dev Context Setup

### Smart Inventory Assistant

---

## Concept

Every time you prompt an AI tool (Claude Code, Cursor, Copilot), you give it 3 things:

1. **The feature** — what you want built
2. **The specs** — the skill/context files for the relevant technology
3. **The project** — epics, boundaries, data models

This folder structure lives inside your repo. You `@mention` the relevant files when prompting.

---

## Project Tech Stack

|Layer|Technology|Why|
|---|---|---|
|Backend Framework|Spring Boot 4 + Java 21|What you learned, Oracle-relevant|
|ORM|Spring Data JPA + Hibernate|Already know it from the course|
|Database|PostgreSQL|Industry standard, better than MySQL for this|
|AI Layer|Spring AI + OpenAI API|Official Spring integration, tool-calling support|
|Frontend|Oracle OJET (Preact-based)|Manager requirement|
|API Docs|Swagger / OpenAPI 3|Auto-generated from annotations|
|Build Tool|Maven|What you used in the course|
|Containerization|Docker + Docker Compose|Local dev parity, OCI deployment ready|
|Version Control|GitHub|Standard|

---

## Context Folder Structure (inside your repo)

```
/ai-context
  /stack
    spring-boot.md
    spring-ai.md
    jpa-postgres.md
    ojet.md
    docker.md
  /project
    product-doc.md         ← the doc we already created
    epics.md               ← scrum overview
    data-models.md         ← entity definitions (created in Epic 1)
    api-contracts.md       ← endpoint specs (created in Epic 2)
  /examples
    entity-example.java
    repository-example.java
    agent-tool-example.java
    ojet-component-example.html
  CONTEXT.md               ← master file that references everything
```

You `@ai-context/CONTEXT.md` in every prompt as the base. Then add the specific skill file for the task.

---

## What Each Skill File Should Define

---

### `spring-boot.md`

- Package structure convention (`controller / service / repository / model / config`)
- Naming conventions (classes, endpoints, variables)
- Error handling pattern (global `@ControllerAdvice`, standard error response shape)
- Response wrapper format (e.g. always return `{ data, message, status }`)
- Validation approach (`@Valid`, Bean Validation annotations)
- How services communicate (no direct repo calls from controllers, always through service layer)
- Logging convention (SLF4J, what to log and where)

**Good source:** https://github.com/gothinkster/spring-boot-realworld-example-app

---

### `spring-ai.md`

- How tool-calling is structured in Spring AI (`@Tool` annotation pattern)
- How the agent is configured (model, temperature, system prompt)
- How tools receive and return data (typed Java objects, not raw strings)
- Error handling for AI responses (timeouts, malformed responses)
- System prompt template (role definition + inventory context)
- Conversation memory config (stateless vs stateful)

**Good source:** https://github.com/spring-projects/spring-ai — `/samples` folder

---

### `jpa-postgres.md`

- Entity conventions (`@Entity`, `@Table` naming, ID strategy)
- Relationship mapping patterns (how you handle `@OneToMany`, `@ManyToOne`)
- Repository pattern (extend `JpaRepository`, custom queries with `@Query`)
- DTO pattern — never expose entities directly from controllers, always map to DTO
- Migration tool: **Flyway** — all schema changes go through migration scripts, never `ddl-auto=update` in prod
- Query conventions (prefer JPQL over native SQL unless performance demands it)
- Pagination standard (`Pageable` on all list endpoints)

**Good source:** https://github.com/spring-projects/spring-data-examples

---

### `ojet.md`

- Component structure (each feature = one folder with its own viewModel + view)
- How data binding works in OJET (observables, `ko.observable`)
- How to call the backend (axios or fetch, where API base URL lives)
- Component naming convention
- How to handle loading/error states in the UI
- Routing pattern (how views are registered and navigated)
- Which OJET components you're using (e.g. `oj-table`, `oj-chart`, `oj-input-text`)

**Good source:** https://github.com/oracle/ojet-cli + Oracle JET Cookbook (jet.oracle.com/jetCookbook)

---

### `docker.md`

- `Dockerfile` structure for Spring Boot (multi-stage build)
- `docker-compose.yml` services (app + postgres)
- Environment variable conventions (never hardcode secrets)
- How to run locally with one command
- Volume setup for Postgres persistence

---

## `CONTEXT.md` — Master Prompt File

This is what you paste or `@mention` at the start of every AI prompt session.

```markdown
# Project: Smart Inventory Assistant

## What It Is
A full-stack retail inventory management app with an AI agent layer.
The manager interacts with inventory through natural language via a chat interface.

## Stack
- Backend: Spring Boot 4, Java 21, Spring AI, Spring Data JPA
- Database: PostgreSQL (Flyway for migrations)
- Frontend: Oracle OJET
- AI: OpenAI API via Spring AI (tool-calling agent)
- Build: Maven, Docker

## Rules
- Controllers never call repositories directly — always through service layer
- Entities are never returned from controllers — always map to DTOs
- All list endpoints are paginated
- Error responses follow the global handler shape: { status, message, data }
- Schema changes go through Flyway migration scripts only
- AI tools are typed Java methods annotated with @Tool

## Project Boundaries
- Single store context (no multi-tenancy)
- No payment processing
- No real POS hardware integration
- Simulated sales/stock data

## References
- Full product doc: @ai-context/project/product-doc.md
- Epics: @ai-context/project/epics.md
- Data models: @ai-context/project/data-models.md
- API contracts: @ai-context/project/api-contracts.md
```

---

## How to Prompt With This System

**Example: You want Claude Code to generate a product CRUD endpoint**

```
@ai-context/CONTEXT.md
@ai-context/stack/spring-boot.md
@ai-context/stack/jpa-postgres.md
@ai-context/project/data-models.md

Generate the full Product CRUD:
- Entity, DTO, Repository, Service, Controller
- Follow the conventions in the spec files
- Include pagination on the GET all endpoint
- Include input validation
- Map responses to the standard error handler
```

**Example: You want it to build an OJET component**

```
@ai-context/CONTEXT.md
@ai-context/stack/ojet.md

Build the low stock alert list component.
- Uses oj-table
- Fetches from GET /api/products?filter=low-stock
- Shows product name, category, current stock, threshold
- Loading and empty state handled
```

---

## Before You Write Code — Epic 1 Checklist

These files need to exist before you use this system effectively:

- [ ] `data-models.md` — define your entities (Product, Category, StockEntry) with fields and relationships
- [ ] `api-contracts.md` — define your endpoints, request/response shapes
- [ ] All stack skill files filled in with your conventions
- [ ] `CONTEXT.md` finalized

Do this before writing a single line of application code. It takes 2–3 hours and saves you 20+.