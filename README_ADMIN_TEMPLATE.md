# 40+ 程序员联盟后台（NestJS + Prisma）可运行模板

## 1. 目录结构

```text
alliance-admin-server/
├─ package.json
├─ tsconfig.json
├─ nest-cli.json
├─ .env
├─ prisma/
│  ├─ schema.prisma
│  └─ seed.ts
└─ src/
   ├─ main.ts
   ├─ app.module.ts
   ├─ prisma/
   │  ├─ prisma.module.ts
   │  └─ prisma.service.ts
   ├─ common/
   │  ├─ guards/jwt-auth.guard.ts
   │  ├─ guards/roles.guard.ts
   │  └─ decorators/roles.decorator.ts
   ├─ auth/
   │  ├─ auth.module.ts
   │  ├─ auth.controller.ts
   │  ├─ auth.service.ts
   │  └─ dto/login.dto.ts
   └─ admin/
      ├─ users/users.controller.ts
      ├─ jobs/jobs.controller.ts
      ├─ posts/posts.controller.ts
      ├─ reports/reports.controller.ts
      └─ dashboard/dashboard.controller.ts
```

## 2. Prisma schema（完整可跑）

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum UserStatus {
  ACTIVE
  BANNED
}

enum JobStatus {
  PENDING
  APPROVED
  REJECTED
  OFFLINE
}

enum PostStatus {
  VISIBLE
  HIDDEN
}

enum ReportStatus {
  OPEN
  PROCESSING
  RESOLVED
  REJECTED
}

enum AdminRole {
  SUPER_ADMIN
  AUDITOR
  OPERATOR
  VIEWER
}

model User {
  id          String     @id @default(cuid())
  phone       String     @unique
  nickname    String?
  status      UserStatus @default(ACTIVE)
  createdAt   DateTime   @default(now())
  updatedAt   DateTime   @updatedAt
  posts       Post[]
  reports     Report[]   @relation("reporter")
}

model AdminUser {
  id           String    @id @default(cuid())
  email        String    @unique
  passwordHash String
  role         AdminRole
  createdAt    DateTime  @default(now())
}

model Company {
  id        String   @id @default(cuid())
  name      String
  jobs      Job[]
  createdAt DateTime @default(now())
}

model Job {
  id          String    @id @default(cuid())
  title       String
  city        String?
  salaryRange String?
  status      JobStatus @default(PENDING)
  companyId   String
  company     Company   @relation(fields: [companyId], references: [id])
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
}

model Post {
  id        String     @id @default(cuid())
  title     String
  content   String
  status    PostStatus @default(VISIBLE)
  authorId  String
  author    User       @relation(fields: [authorId], references: [id])
  comments  Comment[]
  reports   Report[]
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt
}

model Comment {
  id        String   @id @default(cuid())
  content   String
  postId    String
  post      Post     @relation(fields: [postId], references: [id])
  createdAt DateTime @default(now())
}

model Report {
  id          String       @id @default(cuid())
  reason      String
  status      ReportStatus @default(OPEN)
  postId      String
  post        Post         @relation(fields: [postId], references: [id])
  reporterId  String
  reporter    User         @relation("reporter", fields: [reporterId], references: [id])
  createdAt   DateTime     @default(now())
  updatedAt   DateTime     @updatedAt
}

model AuditLog {
  id          String   @id @default(cuid())
  adminId      String
  action      String
  targetType  String
  targetId    String
  detail      Json?
  createdAt   DateTime @default(now())
}
```

## 3. 10 个核心后台 API 示例代码（NestJS Controller）

> 下面示例默认已挂载 `/admin` 前缀，并通过 `JwtAuthGuard + RolesGuard` 保护。

```ts
// src/admin/users/users.controller.ts
import { Body, Controller, Get, Param, Post, Query } from '@nestjs/common';

@Controller('admin/users')
export class UsersController {
  @Get()
  listUsers(@Query('status') status?: 'ACTIVE' | 'BANNED') {
    return { api: 'GET /admin/users', status };
  }

  @Post(':id/ban')
  banUser(@Param('id') id: string, @Body('reason') reason: string) {
    return { api: 'POST /admin/users/:id/ban', id, reason };
  }

  @Post(':id/unban')
  unbanUser(@Param('id') id: string) {
    return { api: 'POST /admin/users/:id/unban', id };
  }
}
```

```ts
// src/admin/jobs/jobs.controller.ts
import { Controller, Get, Param, Post, Query } from '@nestjs/common';

@Controller('admin/jobs')
export class JobsController {
  @Get()
  listJobs(@Query('status') status?: 'PENDING' | 'APPROVED' | 'REJECTED' | 'OFFLINE') {
    return { api: 'GET /admin/jobs', status };
  }

  @Post(':id/approve')
  approveJob(@Param('id') id: string) {
    return { api: 'POST /admin/jobs/:id/approve', id };
  }

  @Post(':id/reject')
  rejectJob(@Param('id') id: string) {
    return { api: 'POST /admin/jobs/:id/reject', id };
  }
}
```

```ts
// src/admin/posts/posts.controller.ts
import { Controller, Get, Param, Post, Query } from '@nestjs/common';

@Controller('admin/posts')
export class PostsController {
  @Get()
  listPosts(@Query('status') status?: 'VISIBLE' | 'HIDDEN') {
    return { api: 'GET /admin/posts', status };
  }

  @Post(':id/hide')
  hidePost(@Param('id') id: string) {
    return { api: 'POST /admin/posts/:id/hide', id };
  }
}
```

```ts
// src/admin/reports/reports.controller.ts
import { Controller, Get, Param, Post, Query } from '@nestjs/common';

@Controller('admin/reports')
export class ReportsController {
  @Get()
  listReports(@Query('status') status?: 'OPEN' | 'PROCESSING' | 'RESOLVED' | 'REJECTED') {
    return { api: 'GET /admin/reports', status };
  }

  @Post(':id/resolve')
  resolveReport(@Param('id') id: string) {
    return { api: 'POST /admin/reports/:id/resolve', id };
  }
}
```

```ts
// src/admin/dashboard/dashboard.controller.ts
import { Controller, Get } from '@nestjs/common';

@Controller('admin/dashboard')
export class DashboardController {
  @Get('metrics')
  metrics() {
    return {
      dau: 188,
      newUsers: 23,
      posts: 41,
      applications: 56,
      pendingReviews: 12,
    };
  }
}
```

## 4. 快速启动命令

```bash
npm i
npx prisma generate
npx prisma migrate dev --name init
npm run start:dev
```

## 5. 建议的下一个动作

1. 用 PrismaService 把示例返回改成真实数据库查询。
2. 给高危操作（封禁/驳回）统一写入 AuditLog。
3. 增加 DTO + class-validator 参数校验。
4. 接 Ant Design Pro 后台页面。
