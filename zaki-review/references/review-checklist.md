# Review Checklist — Zaki's Rules

Apply this checklist during every `/zaki-review` session.
Only report findings with confidence ≥ 75.

---

## Security

- [ ] `@UseGuards` on every route that requires authentication
- [ ] User input validated via DTO + class-validator before reaching service
- [ ] No raw Prisma string interpolation — parameterized queries only
- [ ] No hardcoded secrets, tokens, API keys, or credentials
- [ ] Sensitive data (PII, tokens, passwords) not present in logs or error responses
- [ ] `ConfigService.getOrThrow()` used — not `process.env` directly
- [ ] Rate limiting applied to public endpoints (ThrottlerGuard)
- [ ] CORS config restricts origins in production

---

## Performance

- [ ] **Double query** — same entity fetched more than once in a request? Consolidate with Prisma `include`

  ```typescript
  // Wrong — two round-trips
  const user = await this.prisma.user.findUnique({ where: { id } });
  const userWithPosts = await this.prisma.user.findUnique({
    where: { id },
    include: { posts: true },
  });

  // Right — one query
  const user = await this.prisma.user.findUnique({
    where: { id },
    include: { posts: true },
  });
  ```

- [ ] **N+1** — any loop calling DB per iteration? Batch with `findMany({ where: { id: { in: ids } } })`

- [ ] **Over-fetch** — Prisma selecting all fields when only a subset is needed? Add `select`

- [ ] **Redis cache invalidation** — every `setex` has a paired `del` on mutation in the same service?

- [ ] **BullMQ concurrency** — worker has explicit `concurrency` set? (default is 1 — often too low)

- [ ] **Missing indexes** — filter/sort columns on large tables without index? Flag it.

---

## Patterns (Zaki's Rules)

- [ ] No hardcoded values — all strings/numbers/tokens extracted to `src/common/constants/`
- [ ] `throwAppError(ErrorCodes.X)` used — never `throw new HttpException(...)` or `throw new NotFoundException(...)` directly in services
- [ ] Mapper used — service returns `Mapper.toResponse(result)`, never a raw Prisma model
- [ ] try-catch on every service method that touches DB or external services
- [ ] `if (error instanceof HttpException) throw error` present in catch block
- [ ] No find-by-ID-then-update — single Prisma query with `where`
- [ ] No find-by-ID-then-delete — single Prisma query with `where`
- [ ] No TypeScript `enum` — must use `as const + typeof`
- [ ] No `any` without an explanatory comment
- [ ] No business logic in controllers — thin controllers delegate only
- [ ] DTOs have class-validator decorators on all fields
- [ ] Repository interface used — service depends on interface, not concrete Prisma calls directly
- [ ] Logger used (`new Logger(ClassName.name)`) — not `console.log`

---

## NestJS Idioms

- [ ] HTTP errors as NestJS exceptions (`NotFoundException`, `UnauthorizedException`, etc.) not generic `new Error()`
- [ ] Response formatting via interceptor or `@SerializeOptions` — not manual shaping in controller
- [ ] Global pipes/guards/filters registered at app level — not duplicated per controller
- [ ] No circular module dependencies
- [ ] Env values via `ConfigService.getOrThrow()` — not `process.env`

---

## Architecture

- [ ] Single responsibility — no God Service (5+ injected deps and 200+ lines → consider splitting)
- [ ] Module exports only what other modules actually need
- [ ] Events (`@OnEvent`) only for genuine cross-domain decoupling — prefer direct module import otherwise
- [ ] No abstraction layer with a single implementation and no near-term reason for another
- [ ] No strategy pattern for a two-branch condition — plain `if` is cleaner

---

## Code Quality

- [ ] No floating promises (unhandled async calls without `await`)
- [ ] No commented-out code
- [ ] No magic numbers or strings — use named constants
- [ ] Variable names describe what they contain (`user` not `fetchedUserResult`)
- [ ] JSDoc present on all exported classes and public methods

---

## Tooling & Conventions

- [ ] `pnpm` used — not `npm install` or `yarn add` anywhere in scripts/docs
- [ ] ai_logs entry present for this session (`ai_logs/<today>.md`)
- [ ] Git commit message matches repo style (check `git log --oneline -5`)
- [ ] No debug artifacts (`console.log`, `debugger`, `TODO` without ticket)
