# Architecture Patterns — Zaki's NestJS Starter

Reference: `mouloud240/nestJs-starter`

---

## Folder Structure

```
src/
├── common/
│   ├── constants/          ← injection.ts, jobs.ts, queues.ts (no hardcoded values anywhere)
│   ├── errors/             ← custom error system (see Error System section)
│   │   ├── error-args.ts
│   │   ├── error-codes.ts
│   │   ├── errors.controller.ts
│   │   ├── errors.module.ts
│   │   ├── index.ts
│   │   └── throw-app-error.ts
│   ├── filter/             ← httpException.filter.ts (global exception filter)
│   ├── interceptors/       ← response-formatter.interceptor.ts
│   ├── modules/            ← shared modules: email, async_storage (ALS), etc.
│   ├── types/              ← shared TypeScript types
│   └── utils/              ← helpers: hash, json, object, query, socket
├── config/
│   ├── interfaces/         ← config interfaces
│   ├── app.config.ts
│   ├── auth.config.ts
│   ├── cloud.config.ts
│   ├── db.config.ts
│   ├── elastic-search.config.ts
│   ├── mail.config.ts
│   └── redis.config.ts
├── core/
│   └── <feature>/
│       ├── entities/                         ← TypeORM entity (only if TypeORM project)
│       ├── repository/
│       │   └── <feature>.repository-interface.ts  ← Service depends on this, not concrete
│       ├── v1/                               ← versioned API layer
│       │   ├── dtos/
│       │   │   ├── requests/
│       │   │   │   ├── create-<feature>.dto.ts
│       │   │   │   └── update-<feature>.dto.ts
│       │   │   └── responses/
│       │   │       └── <feature>-response.dto.ts
│       │   ├── mappers/
│       │   │   └── <feature>.mapper.ts       ← maps Prisma model → ResponseDto
│       │   ├── <feature>.controller.ts       ← thin: delegates only
│       │   ├── <feature>.controller.spec.ts
│       │   ├── <feature>.service.ts          ← business logic
│       │   └── <feature>.service.spec.ts
│       └── <feature>.module.ts
├── infrastructure/
│   ├── clusters/           ← PM2 cluster setup
│   ├── cloudinary/         ← cloud storage module
│   ├── db/                 ← DB module (Prisma or TypeORM)
│   ├── queue/              ← BullMQ processors per domain (mail, search, upload)
│   └── search/             ← ElasticSearch service
├── monitoring/
│   ├── health/             ← health check endpoint
│   └── logger/             ← structured logger (interfaces, interceptor, service)
└── security/
    └── rate-limiting/      ← throttler module
```

---

## ORM Detection

Check `package.json` to determine the ORM in use:

- `"@prisma/client"` → use Prisma patterns
- `"typeorm"` → use TypeORM patterns
- When in doubt: prefer Prisma — it's the default in the starter

---

## Prisma Patterns

### Schema conventions

- `@@map` for snake_case table names
- `@relation` always explicit
- Soft delete via `deletedAt DateTime?`
- Prisma enums in schema are fine; TypeScript `enum` is forbidden

### Query rules

**Single-query mutations — never find then mutate:**

```typescript
// Wrong — two round-trips
const record = await this.prisma.model.findUnique({ where: { id } });
await this.prisma.model.update({ where: { id }, data: { ... } });

// Right — one query
await this.prisma.model.update({ where: { id }, data: { ... } });
```

**Delete:**

```typescript
// Wrong
const record = await this.prisma.model.findUnique({ where: { id } });
await this.prisma.model.delete({ where: { id } });

// Right
await this.prisma.model.delete({ where: { id } });
// Prisma throws P2025 if not found — catch it and throw NotFoundException
```

**Avoid N+1 — use include/select:**

```typescript
// Wrong — N+1
const users = await this.prisma.user.findMany();
for (const user of users) {
  const posts = await this.prisma.post.findMany({ where: { userId: user.id } });
}

// Right — single query with include
const users = await this.prisma.user.findMany({ include: { posts: true } });
```

**Batch reads:**

```typescript
await this.prisma.model.findMany({ where: { id: { in: ids } } });
```

---

## TypeScript Conventions

### No `enum` — use `as const + typeof`

```typescript
// Wrong — enum compiles to IIFE, doesn't narrow cleanly
enum UserRole {
  Admin = "admin",
  Member = "member",
}

// Right — zero cost, works with Prisma, Zod, everything
export const UserRole = {
  Admin: "admin",
  Member: "member",
} as const;
export type UserRole = (typeof UserRole)[keyof typeof UserRole];
// UserRole is 'admin' | 'member'
```

### No `any` without comment

```typescript
// Wrong
const data: any = response.data;

// Right — explain why
// eslint-disable-next-line @typescript-eslint/no-explicit-any
const data = response.data as Record<string, unknown>; // SDK returns untyped response
```

---

## NestJS Conventions

### Logger — never console.log

```typescript
private readonly logger = new Logger(FeatureService.name);
this.logger.log('message');
this.logger.error('error', error.stack);
```

### Env vars — always ConfigService.getOrThrow

```typescript
// Wrong
const host = process.env.REDIS_HOST;

// Right — throws on startup if missing
const host = this.configService.getOrThrow<string>("REDIS_HOST");
```

### Error pattern — every service method touching DB or external

```typescript
async methodName(dto: InputDto): Promise<OutputDto> {
  try {
    return await this.prisma.model.update({
      where: { id: dto.id },
      data: { field: dto.field },
    });
  } catch (error) {
    if (error instanceof HttpException) throw error;
    // Prisma P2025 = record not found
    if (error?.code === 'P2025') {
      throw new HttpException('Record not found', HttpStatus.NOT_FOUND);
    }
    throw new HttpException('Operation failed', HttpStatus.INTERNAL_SERVER_ERROR);
  }
}
```

### Module encapsulation

```typescript
@Module({
  imports: [PrismaModule, RedisModule],
  providers: [FeatureService, FeatureRepository],
  controllers: [FeatureController],
  exports: [FeatureService], // export only what others need
})
export class FeatureModule {}
```

Add to `src/core/core.module.ts` imports array.

### Event emission — only for genuine cross-domain decoupling

```typescript
// Wrong — events to avoid thinking about structure
this.eventEmitter.emit("user.created", user); // same domain

// Right — direct call when modules are related
await this.notificationService.sendWelcomeEmail(user);

// Right — genuine cross-domain fan-out
this.eventEmitter.emit("payment.completed", new PaymentCompletedEvent(data));
```

---

## Redis Patterns

Every cache set must have a paired delete on mutation in the same service:

```typescript
async getUser(id: string): Promise<User> {
  const cached = await this.redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached);
  const user = await this.prisma.user.findUnique({ where: { id } });
  await this.redis.setex(`user:${id}`, 300, JSON.stringify(user));
  return user;
}

async updateUser(id: string, dto: UpdateUserDto): Promise<User> {
  const user = await this.prisma.user.update({ where: { id }, data: dto });
  await this.redis.del(`user:${id}`); // always paired
  return user;
}
```

**Do not cache without a documented invalidation strategy.**

---

## Performance Decision Table

| Scenario                                               | Recommendation                                                                                                   |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| High-frequency reads, rarely-changing data             | Redis cache with TTL + paired `del`                                                                              |
| Ordered/ranked data (leaderboard, feed)                | Redis sorted set                                                                                                 |
| Background work (email, resize, index)                 | BullMQ job                                                                                                       |
| Real-time fan-out to multiple clients                  | Redis Pub/Sub or Streams                                                                                         |
| Reliable async + retry                                 | BullMQ (Redis-backed)                                                                                            |
| Horizontal scaling shared state                        | Redis                                                                                                            |
| Full-text search                                       | ElasticSearch                                                                                                    |
| Forground Job need a big query (counting or something) | use BullMQ to treat it in bg and use order list for redis or cache it or redis persistent to get it in Forground |

---

## ai_logs Rule

Every session that produces code changes must append to `ai_logs/<today_utc_date>.md`:

```markdown
## Session: <date>

**User:** <git author name>
**Prompt:** <summary of what was asked>

**Files changed:**

- `path/to/file.ts` — created / modified: brief description

**Highlights:**

- Key decisions or non-obvious changes
- Line ranges of significant changes (e.g. lines 45–89: added try-catch pattern)
```

Format: `YYYY-MM-DD.md`. Create the file if it doesn't exist.

---

## Package Manager

Always `pnpm`. Never `npm install` or `yarn add` unless the project already uses one of them.

```bash
pnpm add <package>
pnpm add -D <package>
pnpm tsc --noEmit
pnpm build
pnpm test
```

---

## No Hardcoded Values

Never hardcode strings, numbers, or identifiers inline. Every constant lives in `src/common/constants/`.

```typescript
// Wrong
await this.queue.add('send-email', data);
await this.redis.setex(`user:${id}`, 300, value);
if (user.role === 'admin') { ... }

// Right
import { QUEUES } from '../../../common/constants/queues';
import { CACHE_TTL } from '../../../common/constants/cache';
import { UserRole } from '../../../common/constants/roles';

await this.queue.add(QUEUES.MAIL, data);
await this.redis.setex(`user:${id}`, CACHE_TTL.USER, value);
if (user.role === UserRole.Admin) { ... }
```

Constants files:
- `queues.ts` — queue names as `as const`
- `jobs.ts` — job names as `as const`
- `injection.ts` — DI tokens as `Symbol()`
- `cache.ts` — TTL values in seconds
- `roles.ts` — role constants as `as const + typeof`

---

## Error System (`src/common/errors/`)

Never throw `HttpException` directly in services. Use the custom error system.

### `error-codes.ts` — all error codes in one place
```typescript
export const ErrorCodes = {
  USER_NOT_FOUND: 'USER_NOT_FOUND',
  EMAIL_ALREADY_EXISTS: 'EMAIL_ALREADY_EXISTS',
  INVALID_CREDENTIALS: 'INVALID_CREDENTIALS',
  UNAUTHORIZED: 'UNAUTHORIZED',
  OPERATION_FAILED: 'OPERATION_FAILED',
} as const;
export type ErrorCode = typeof ErrorCodes[keyof typeof ErrorCodes];
```

### `error-args.ts` — error metadata (status code + message per code)
```typescript
import { HttpStatus } from '@nestjs/common';
import { ErrorCode } from './error-codes';

export const ErrorArgs: Record<ErrorCode, { status: HttpStatus; message: string }> = {
  USER_NOT_FOUND:         { status: HttpStatus.NOT_FOUND,    message: 'User not found' },
  EMAIL_ALREADY_EXISTS:   { status: HttpStatus.CONFLICT,     message: 'Email already registered' },
  INVALID_CREDENTIALS:    { status: HttpStatus.UNAUTHORIZED, message: 'Invalid credentials' },
  UNAUTHORIZED:           { status: HttpStatus.FORBIDDEN,    message: 'Access denied' },
  OPERATION_FAILED:       { status: HttpStatus.INTERNAL_SERVER_ERROR, message: 'Operation failed' },
};
```

### `throw-app-error.ts` — the single throw utility
```typescript
import { HttpException } from '@nestjs/common';
import { ErrorCode, ErrorCodes } from './error-codes';
import { ErrorArgs } from './error-args';

/**
 * Throws an HttpException using the centralized error registry.
 * @param code - Error code from ErrorCodes
 * @throws HttpException with the registered status and message
 */
export function throwAppError(code: ErrorCode): never {
  const { status, message } = ErrorArgs[code];
  throw new HttpException({ code, message }, status);
}
```

### Usage in services
```typescript
import { throwAppError } from '../../../common/errors';
import { ErrorCodes } from '../../../common/errors';

async findById(id: string): Promise<UserResponseDto> {
  try {
    const user = await this.prisma.user.findUnique({ where: { id } });
    if (!user) throwAppError(ErrorCodes.USER_NOT_FOUND);
    return UserMapper.toResponse(user);
  } catch (error) {
    if (error instanceof HttpException) throw error;
    throwAppError(ErrorCodes.OPERATION_FAILED);
  }
}
```

### `index.ts` — barrel export
```typescript
export * from './error-codes';
export * from './error-args';
export * from './throw-app-error';
```

---

## Mapper Pattern

Every service method returns raw Prisma data internally. The **mapper** transforms it to a ResponseDto before leaving the service layer. Never return a raw Prisma model to a controller.

### Location
```
src/core/<feature>/v1/mappers/<feature>.mapper.ts
```

### Structure
```typescript
// src/core/user/v1/mappers/user.mapper.ts
import { User } from '@prisma/client';
import { UserResponseDto } from '../dtos/responses/user-response.dto';

/**
 * Maps Prisma User model to UserResponseDto.
 */
export class UserMapper {
  /**
   * Maps a single user to response DTO.
   * @param user - Prisma User model
   * @returns UserResponseDto
   */
  static toResponse(user: User): UserResponseDto {
    return {
      id: user.id,
      email: user.email,
      name: user.name,
      createdAt: user.createdAt,
      // passwordHash intentionally excluded
    };
  }

  /**
   * Maps an array of users to response DTOs.
   * @param users - Array of Prisma User models
   * @returns UserResponseDto[]
   */
  static toResponseList(users: User[]): UserResponseDto[] {
    return users.map(UserMapper.toResponse);
  }
}
```

### Usage in service
```typescript
async findAll(): Promise<UserResponseDto[]> {
  try {
    const users = await this.prisma.user.findMany();
    return UserMapper.toResponseList(users);
  } catch (error) {
    if (error instanceof HttpException) throw error;
    throwAppError(ErrorCodes.OPERATION_FAILED);
  }
}
```

**Rules:**
- Mapper is always a static class in `v1/mappers/`
- Service always calls mapper before returning — never return raw Prisma model
- Mapper never has dependencies (no DI) — pure transformation only
- One mapper per feature, with `toResponse()` and `toResponseList()` at minimum
