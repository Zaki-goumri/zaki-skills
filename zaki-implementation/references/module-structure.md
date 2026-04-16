# Module Structure — Zaki's NestJS Starter Template

Reference: `mouloud240/nestJs-starter` — `src/core/user/` pattern

---

## New Feature Module Layout

```
src/core/<feature>/
├── repository/
│   └── <feature>.repository-interface.ts     ← Interface — service depends on this
├── v1/                                        ← Versioned API layer
│   ├── dtos/
│   │   ├── requests/
│   │   │   ├── create-<feature>.dto.ts        ← class-validator decorators
│   │   │   └── update-<feature>.dto.ts
│   │   └── responses/
│   │       └── <feature>-response.dto.ts      ← shape of what leaves the service
│   ├── mappers/
│   │   └── <feature>.mapper.ts               ← Prisma model → ResponseDto (static class)
│   ├── <feature>.controller.ts               ← Thin: delegates only, no logic
│   ├── <feature>.controller.spec.ts
│   ├── <feature>.service.ts                  ← Business logic, try-catch, always uses mapper
│   └── <feature>.service.spec.ts
└── <feature>.module.ts
```

> Note: `entities/` folder is only used in TypeORM projects. For Prisma projects, the schema is in `prisma/schema.prisma` — no entity files needed.

Common errors folder (shared, created once per project):
```
src/common/errors/
├── error-codes.ts       ← all error codes as `as const`
├── error-args.ts        ← status + message per code
├── throw-app-error.ts   ← throwAppError(code) utility
├── errors.module.ts
├── errors.controller.ts
└── index.ts             ← barrel export
```

---

## Repository Interface

```typescript
// src/core/user/repository/user.repository-interface.ts
export interface IUserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  create(data: CreateUserData): Promise<User>;
  update(id: string, data: UpdateUserData): Promise<User>;
  delete(id: string): Promise<void>;
}

export const USER_REPOSITORY = Symbol('USER_REPOSITORY');
```

Inject via token in service:
```typescript
constructor(
  @Inject(USER_REPOSITORY) private readonly userRepo: IUserRepository,
) {}
```

---

## Service Template

```typescript
// src/core/user/v1/user.service.ts
import { Injectable, Logger, HttpException } from '@nestjs/common';
import { PrismaService } from '../../../infrastructure/db/prisma.service';
import { throwAppError, ErrorCodes } from '../../../common/errors';
import { CreateUserDto } from './dtos/requests/create-user.dto';
import { UserResponseDto } from './dtos/responses/user-response.dto';
import { UserMapper } from './mappers/user.mapper';

/**
 * Handles all user business logic.
 */
@Injectable()
export class UserService {
  private readonly logger = new Logger(UserService.name);

  constructor(private readonly prisma: PrismaService) {}

  /**
   * Creates a new user.
   * @param dto - Validated user creation payload
   * @returns Created user response DTO
   * @throws ErrorCodes.EMAIL_ALREADY_EXISTS when email is taken
   */
  async create(dto: CreateUserDto): Promise<UserResponseDto> {
    try {
      const user = await this.prisma.user.create({ data: dto });
      return UserMapper.toResponse(user);
    } catch (error) {
      if (error instanceof HttpException) throw error;
      if ((error as { code?: string })?.code === 'P2002') {
        throwAppError(ErrorCodes.EMAIL_ALREADY_EXISTS);
      }
      this.logger.error('create user failed', (error as Error).stack);
      throwAppError(ErrorCodes.OPERATION_FAILED);
    }
  }

  /**
   * Finds a user by ID.
   * @param id - User UUID
   * @returns User response DTO
   * @throws ErrorCodes.USER_NOT_FOUND when user does not exist
   */
  async findById(id: string): Promise<UserResponseDto> {
    try {
      const user = await this.prisma.user.findUnique({ where: { id } });
      if (!user) throwAppError(ErrorCodes.USER_NOT_FOUND);
      return UserMapper.toResponse(user!);
    } catch (error) {
      if (error instanceof HttpException) throw error;
      this.logger.error('findById failed', (error as Error).stack);
      throwAppError(ErrorCodes.OPERATION_FAILED);
    }
  }
}
```

## Mapper Template

```typescript
// src/core/user/v1/mappers/user.mapper.ts
import { User } from '@prisma/client';
import { UserResponseDto } from '../dtos/responses/user-response.dto';

/**
 * Maps Prisma User model to response DTOs.
 */
export class UserMapper {
  /**
   * Maps a single user to response DTO.
   * @param user - Prisma User model
   * @returns UserResponseDto (no sensitive fields)
   */
  static toResponse(user: User): UserResponseDto {
    return {
      id: user.id,
      email: user.email,
      name: user.name,
      createdAt: user.createdAt,
    };
  }

  /**
   * Maps an array of users to response DTOs.
   * @param users - Prisma User models
   * @returns UserResponseDto[]
   */
  static toResponseList(users: User[]): UserResponseDto[] {
    return users.map(UserMapper.toResponse);
  }
}
```

---

## Controller Template

```typescript
// src/core/user/v1/user.controller.ts
import { Controller, Get, Post, Body, Param, UseGuards } from '@nestjs/common';
import { ApiTags, ApiBearerAuth } from '@nestjs/swagger';
import { UserService } from './user.service';
import { CreateUserDto } from './dtos/requests/create-user.dto';
import { AccessTokenGuard } from '../../authentication/guards/access-token.guard';

/**
 * User API endpoints.
 * @tag users
 */
@ApiTags('users')
@ApiBearerAuth()
@UseGuards(AccessTokenGuard)
@Controller({ path: 'users', version: '1' })
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.userService.create(dto);
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.userService.findById(id);
  }
}
```

---

## DTO Templates

### Request DTO
```typescript
// src/core/user/v1/dtos/requests/create-user.dto.ts
import { IsEmail, IsString, MinLength } from 'class-validator';
import { ApiProperty } from '@nestjs/swagger';

export class CreateUserDto {
  @ApiProperty({ example: 'user@example.com' })
  @IsEmail()
  email: string;

  @ApiProperty({ example: 'John Doe' })
  @IsString()
  @MinLength(2)
  name: string;
}
```

### Response DTO
```typescript
// src/core/user/v1/dtos/responses/user-response.dto.ts
import { Exclude, Expose } from 'class-transformer';

@Exclude()
export class UserResponseDto {
  @Expose() id: string;
  @Expose() email: string;
  @Expose() name: string;
  @Expose() createdAt: Date;
  // passwordHash is excluded by default via @Exclude()
}
```

---

## Module Template

```typescript
// src/core/user/user.module.ts
import { Module } from '@nestjs/common';
import { UserService } from './v1/user.service';
import { UserController } from './v1/user.controller';

@Module({
  providers: [UserService],
  controllers: [UserController],
  exports: [UserService],
})
export class UserModule {}
```

**Add to `src/core/core.module.ts`:**
```typescript
@Module({
  imports: [
    // ... existing
    UserModule,   // ← add here
  ],
})
export class CoreModule {}
```

---

## Queue Processor Template (BullMQ)

```typescript
// src/infrastructure/queue/<domain>/<domain>.processor.ts
import { Processor, WorkerHost } from '@nestjs/bullmq';
import { Job } from 'bullmq';
import { Logger } from '@nestjs/common';
import { QUEUES } from '../../../common/constants/queues';

@Processor(QUEUES.FEATURE_QUEUE)
export class FeatureProcessor extends WorkerHost {
  private readonly logger = new Logger(FeatureProcessor.name);

  async process(job: Job<FeatureJobData>): Promise<void> {
    try {
      // process job
    } catch (error) {
      this.logger.error(`Job ${job.id} failed`, (error as Error).stack);
      throw error; // BullMQ retries on throw
    }
  }
}
```
