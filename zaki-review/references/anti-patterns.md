# Anti-Patterns — Common Mistakes to Flag

Each entry: what it is, why it's wrong, and the correct fix.

---

## 1. Fat Controller

**What:** Business logic inside the controller method.

```typescript
// Wrong
@Post('transfer')
async transfer(@Body() dto: TransferDto) {
  const user = await this.prisma.user.findUnique({ where: { id: dto.userId } });
  if (user.balance < dto.amount) throw new BadRequestException('Insufficient balance');
  await this.prisma.user.update({ where: { id: dto.userId }, data: { balance: user.balance - dto.amount } });
  return { success: true };
}

// Right — controller only delegates
@Post('transfer')
async transfer(@Body() dto: TransferDto) {
  return this.paymentService.transfer(dto);
}
```

---

## 2. Double Query (Same Entity)

**What:** Fetching the same entity twice in one request cycle.

```typescript
// Wrong — two round-trips
const user = await this.prisma.user.findUnique({ where: { id } });
const userWithOrg = await this.prisma.user.findUnique({ where: { id }, include: { org: true } });

// Right — one query
const user = await this.prisma.user.findUnique({ where: { id }, include: { org: true } });
```

---

## 3. Find-Then-Mutate

**What:** Fetching a record only to immediately update or delete it.

```typescript
// Wrong — unnecessary find round-trip
const record = await this.prisma.model.findUnique({ where: { id } });
if (!record) throw new NotFoundException();
await this.prisma.model.update({ where: { id }, data: dto });

// Right — Prisma throws P2025 if not found; catch it
await this.prisma.model.update({ where: { id }, data: dto });
// In catch: if error.code === 'P2025' → throw NotFoundException
```

---

## 4. N+1 Queries

**What:** Calling the DB per item in a loop.

```typescript
// Wrong — N+1
const users = await this.prisma.user.findMany();
for (const user of users) {
  user.posts = await this.prisma.post.findMany({ where: { userId: user.id } });
}

// Right — batch with include
const users = await this.prisma.user.findMany({ include: { posts: true } });

// Or batch read
const posts = await this.prisma.post.findMany({ where: { userId: { in: userIds } } });
```

---

## 5. Cache Without Invalidation

**What:** Setting a Redis cache without a paired delete on mutation.

```typescript
// Wrong — cache is set, never cleared on update
async getUser(id: string) {
  const cached = await this.redis.get(`user:${id}`);
  if (cached) return JSON.parse(cached);
  const user = await this.prisma.user.findUnique({ where: { id } });
  await this.redis.setex(`user:${id}`, 3600, JSON.stringify(user));
  return user;
}

// If updateUser() exists but doesn't call redis.del('user:' + id) → BUG

// Right — always paired in the same service
async updateUser(id: string, dto: UpdateUserDto) {
  const user = await this.prisma.user.update({ where: { id }, data: dto });
  await this.redis.del(`user:${id}`); // paired invalidation
  return user;
}
```

---

## 6. TypeScript `enum`

**What:** Using TypeScript native `enum` instead of `as const + typeof`.

```typescript
// Wrong — compiles to IIFE, doesn't narrow cleanly, bad DX with Prisma/Zod
enum Status { Active = 'active', Inactive = 'inactive' }

// Right — zero runtime cost, full type safety, works everywhere
export const Status = { Active: 'active', Inactive: 'inactive' } as const;
export type Status = typeof Status[keyof typeof Status];
// Status is 'active' | 'inactive'
```

---

## 7. Pattern Overkill

**What:** Applying design patterns to problems that a plain `if` solves.

```typescript
// Wrong — strategy pattern for two cases that won't grow
class EmailNotifier implements INotifier { notify() { ... } }
class SmsNotifier implements INotifier { notify() { ... } }
const notifierMap = { email: new EmailNotifier(), sms: new SmsNotifier() };
notifierMap[type].notify(data);

// Right — it's just two cases
if (channel === 'email') await this.sendEmail(data);
else await this.sendSms(data);
```

---

## 8. Silent Catch

**What:** Catching errors and swallowing them silently.

```typescript
// Wrong — error disappears
try {
  await this.prisma.user.create({ data });
} catch (e) {}

// Right — always throw or log
try {
  await this.prisma.user.create({ data });
} catch (error) {
  if (error instanceof HttpException) throw error;
  this.logger.error('create failed', (error as Error).stack);
  throw new InternalServerErrorException('Failed to create user');
}
```

---

## 9. Direct `process.env` Access

**What:** Reading environment variables directly instead of through ConfigService.

```typescript
// Wrong — undefined silently if not set; can't be validated at startup
const host = process.env.REDIS_HOST;

// Right — throws on startup if key is missing
const host = this.configService.getOrThrow<string>('REDIS_HOST');
```

---

## 10. Event Emission for Same-Domain Calls

**What:** Using `EventEmitter` to call services in the same domain to avoid thinking about dependencies.

```typescript
// Wrong — indirect, harder to trace, same domain
this.eventEmitter.emit('user.created', user);
// NotificationService is in the same module scope

// Right — direct call
await this.notificationService.sendWelcomeEmail(user);

// Events are correct for genuine cross-domain fan-out only
this.eventEmitter.emit('payment.completed', new PaymentCompletedEvent(data));
```

---

## 11. `npm` / `yarn` in Scripts or Docs

**What:** Using `npm install` or `yarn add` in any script, README, or comment.

```bash
# Wrong
npm install
yarn add @nestjs/common

# Right
pnpm add @nestjs/common
```

---

## 13. Hardcoded Values

**What:** Inline strings, numbers, or identifiers that should be named constants.

```typescript
// Wrong
await this.queue.add('send-email', payload);
await this.redis.setex(`user:${id}`, 300, value);
if (user.role === 'admin') { ... }

// Right
import { QUEUES } from '../../../common/constants/queues';
import { CACHE_TTL } from '../../../common/constants/cache';
import { UserRole } from '../../../common/constants/roles';

await this.queue.add(QUEUES.MAIL, payload);
await this.redis.setex(`user:${id}`, CACHE_TTL.USER, value);
if (user.role === UserRole.Admin) { ... }
```

---

## 14. Direct HttpException in Services

**What:** Throwing `HttpException`, `NotFoundException`, etc. directly instead of using the error system.

```typescript
// Wrong — message and status are scattered everywhere
throw new NotFoundException('User not found');
throw new HttpException('Email already registered', HttpStatus.CONFLICT);

// Right — centralized, consistent, typed
throwAppError(ErrorCodes.USER_NOT_FOUND);
throwAppError(ErrorCodes.EMAIL_ALREADY_EXISTS);
// message + status live in error-args.ts — one place to change
```

---

## 15. Raw Prisma Model Returned from Service

**What:** Returning a Prisma model directly to the controller without mapping.

```typescript
// Wrong — exposes passwordHash, internal DB fields, unexpected shape
async findById(id: string) {
  return this.prisma.user.findUnique({ where: { id } });
}

// Right — mapper controls exactly what leaves the service
async findById(id: string): Promise<UserResponseDto> {
  const user = await this.prisma.user.findUnique({ where: { id } });
  if (!user) throwAppError(ErrorCodes.USER_NOT_FOUND);
  return UserMapper.toResponse(user!);
}
```

---

## 12. Over-Fetch

**What:** Prisma queries selecting all fields when only a subset is needed.

```typescript
// Wrong — returns passwordHash to caller
const user = await this.prisma.user.findUnique({ where: { id } });

// Right — select only what's needed
const user = await this.prisma.user.findUnique({
  where: { id },
  select: { id: true, email: true, name: true, createdAt: true },
});
```
