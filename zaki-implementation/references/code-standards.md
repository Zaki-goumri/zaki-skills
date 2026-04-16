# Code Standards — Zaki's Rules

---

## Stack

- **ORM**: Prisma (detect from `package.json` → `@prisma/client`). Use Prisma client patterns.
- **Package manager**: `pnpm` always. Never `npm install` or `yarn add`.
- **Framework**: NestJS with TypeScript strict mode.
- **Language**: TypeScript — no `any`, no `enum`, explicit return types.

---

## TypeScript

### No `enum` — always `as const + typeof`

```typescript
// Wrong
enum UserRole {
  Admin = "admin",
  Member = "member",
}

// Right
export const UserRole = {
  Admin: "admin",
  Member: "member",
} as const;
export type UserRole = (typeof UserRole)[keyof typeof UserRole];
// Result: 'admin' | 'member' — works with Prisma, Zod, class-validator
```

### No `any` without comment

```typescript
// Wrong
const result: any = await externalApi();

// Right — explain why
const result = (await externalApi()) as unknown; // SDK doesn't export types
```

### Explicit return types on all public/exported methods

```typescript
// Wrong
async createUser(dto: CreateUserDto) { ... }

// Right
async createUser(dto: CreateUserDto): Promise<UserResponseDto> { ... }
```

### No floating promises

```typescript
// Wrong
this.mailer.send(email); // fire and forget without handling

// Right — use BullMQ job for true fire-and-forget
await this.emailQueue.add("send", email);
```

---

## NestJS Rules

### Logger — never console.log

```typescript
@Injectable()
export class FeatureService {
  private readonly logger = new Logger(FeatureService.name);

  async doSomething(): Promise<void> {
    this.logger.log("Starting operation");
    this.logger.error("Failed", error.stack);
    this.logger.debug({ event: "op", userId, t: Date.now() }); // structured
  }
}
```

### Env vars — ConfigService.getOrThrow

```typescript
// Wrong — silent undefined
const host = process.env.REDIS_HOST;

// Right — fails fast on startup if missing
const host = this.configService.getOrThrow<string>("REDIS_HOST");
```

### HTTP errors — NestJS exceptions, not generic Error

```typescript
// Wrong
throw new Error("Not found");

// Right
throw new NotFoundException("User not found");
throw new UnauthorizedException("Invalid credentials");
throw new ConflictException("Email already registered");
throw new BadRequestException("Invalid input");
throw new InternalServerErrorException("Operation failed");
```

### Error pattern — use throwAppError, never throw HttpException directly

```typescript
import { throwAppError, ErrorCodes } from '../../../common/errors';

async methodName(dto: InputDto): Promise<OutputDto> {
  try {
    const result = await this.prisma.model.update({
      where: { id: dto.id },
      data: { field: dto.field },
    });
    return FeatureMapper.toResponse(result); // always map before returning
  } catch (error) {
    if (error instanceof HttpException) throw error; // re-throw as-is
    if ((error as { code?: string })?.code === 'P2025') {
      throwAppError(ErrorCodes.RECORD_NOT_FOUND);
    }
    this.logger.error('methodName failed', (error as Error).stack);
    throwAppError(ErrorCodes.OPERATION_FAILED);
  }
}
```

Error codes live in `src/common/errors/error-codes.ts` — never write raw strings in `throw`.

---

## JSDoc — Required on All Exported Classes and Public Methods

```typescript
/**
 * Creates a new feature record.
 *
 * @param dto - Validated creation payload
 * @returns The created feature response DTO
 * @throws NotFoundException when parent resource does not exist
 * @throws ConflictException when unique constraint is violated
 * @example
 * const result = await featureService.create({ name: 'test', parentId: '123' });
 */
async create(dto: CreateFeatureDto): Promise<FeatureResponseDto> {
```

---

## Naming

| Entity                      | Convention       | Example                          |
| --------------------------- | ---------------- | -------------------------------- |
| Variables, methods          | camelCase        | `userId`, `findByEmail`          |
| Classes, interfaces, types  | PascalCase       | `UserService`, `IUserRepository` |
| Module-level constants      | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`                |
| File names                  | kebab-case       | `user-response.dto.ts`           |
| DB columns (Prisma `@@map`) | snake_case       | `created_at`                     |

---

## Prisma Patterns

```typescript
// Single-query update (never find-then-update)
await this.prisma.user.update({ where: { id }, data: { name: dto.name } });

// Single-query delete (never find-then-delete)
await this.prisma.user.delete({ where: { id } });

// Avoid N+1 — use include
await this.prisma.user.findMany({ include: { posts: true } });

// Batch reads
await this.prisma.user.findMany({ where: { id: { in: ids } } });

// Select only needed fields
await this.prisma.user.findUnique({
  where: { id },
  select: { id: true, email: true, name: true }, // not passwordHash
});
```

---

## Code Quality Checklist

Before marking a subtask `[✓]`:

- [ ] Tests written first (red → green) when required
- [ ] `pnpm tsc --noEmit` passes
- [ ] `pnpm build` succeeds
- [ ] No TypeScript `enum` — `as const + typeof` used instead
- [ ] No `any` without comment (only if needed else avoid any)
- [ ] Before add any func of method as help check if it's exist if no create it in the file that u need it else move it to global file and use it
- [ ] No hardcoded strings/numbers — all constants in `src/common/constants/`
- [ ] throwAppError(ErrorCodes.X) used — never `throw new HttpException(...)` directly
- [ ] Mapper used — service always returns `Mapper.toResponse(result)`, never raw Prisma model
- [ ] try-catch on all service methods touching DB/external
- [ ] No find-then-mutate in Prisma
- [ ] Logger used, not console.log
- [ ] ConfigService.getOrThrow, not process.env
- [ ] pnpm used, not npm/yarn
- [ ] Repository interface referenced by service (not concrete class)
- [ ] Module exports only what's needed
- [ ] ai_logs entry appended
- [ ] Git log checked — commit matches repo style

---

## Git Conventions

Check `git log --oneline -10` before committing — match the repo's exact style.

```bash
git commit -m "feat(feature): add create endpoint with validation"   # conventional
git commit -m "Add feature creation endpoint"                         # imperative
```

Branch prefixes: `feat/`, `fix/`, `chore/`, `refactor/`
