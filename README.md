# 科研课题管理系统（MVP）

已完成第一版可运行骨架，技术栈为 `NestJS + React + MySQL`，当前已打通：

- 课题申报创建（`POST /projects`）
- 课题台账列表（`GET /projects`）
- 课题详情（`GET /projects/:id`）
- 状态流转（`POST /workflow/transition`）
- 流转规则查看（`GET /workflow/rules`）

## 目录结构

- `backend`：NestJS 后端 + Prisma
- `frontend`：React 前端（Vite）
- `docker-compose.yml`：MySQL 本地环境
- `背景文档`：需求与业务资料

## 本地启动

### 1) 启动 MySQL

```bash
docker compose up -d
```

### 2) 初始化后端

```bash
cd backend
npm install
npm run prisma:generate
npx prisma migrate dev --name init
npm run start:dev
```

后端默认端口：`3000`

### 3) 启动前端

```bash
cd frontend
npm install
npm run dev
```

前端默认端口：`5173`

## 状态机（当前实现）

- `DRAFT` -> `PENDING_DEPARTMENT_REVIEW`（SUBMIT）
- `PENDING_DEPARTMENT_REVIEW` -> `PENDING_RD_PRE_REVIEW`（APPROVE）
- `PENDING_RD_PRE_REVIEW` -> `PENDING_APPROVAL`（APPROVE）
- `PENDING_APPROVAL` -> `IN_PROGRESS`（APPROVE）
- `IN_PROGRESS` -> `PENDING_ACCEPTANCE`（SUBMIT）
- `PENDING_ACCEPTANCE` -> `ACCEPTANCE_REVIEW`（APPROVE）
- `ACCEPTANCE_REVIEW` -> `PENDING_CLOSURE_APPROVAL`（APPROVE）
- `PENDING_CLOSURE_APPROVAL` -> `OUTPUT_REGISTRATION`（APPROVE）
- `OUTPUT_REGISTRATION` -> `ARCHIVED`（APPROVE）

驳回路径当前回退到前置阶段（见 `backend/src/workflow/workflow-rules.ts`）。

## 下一步建议（第二版）

- 增加用户/角色/权限模型
- 增加待办中心（按审批人拉取任务）
- 完善中期、变更、经费、验收专用页面和接口
- 增加附件上传与归档校验
