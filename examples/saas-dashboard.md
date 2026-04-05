# TaskFlow — Team Task Management Dashboard

## Meta

| Key | Value |
|-----|-------|
| type | saas |
| framework | next.js |
| styling | tailwind-v4 |
| design | dark-glass |
| deploy | railway |

## Capabilities

- [x] auth
- [x] database
- [x] realtime
- [ ] email
- [ ] pdf
- [ ] 3d-webgl
- [ ] payment
- [ ] file-upload
- [ ] i18n

## Routes

| Route | Purpose | Access |
|-------|---------|--------|
| `/` | Landing page with product intro | public |
| `/login` | Authentication page | public |
| `/register` | New user registration | public |
| `/dashboard` | Main dashboard with stats overview | auth |
| `/dashboard/tasks` | Task list with filtering and search | auth |
| `/dashboard/tasks/[id]` | Task detail view | auth |
| `/dashboard/team` | Team members and roles | auth |
| `/admin` | Admin panel — user and system management | admin |

## Data model

### User
- id: string (uuid)
- email: string
- name: string
- avatar: string (url)
- role: "member" | "manager" | "admin"
- createdAt: Date

### Task
- id: string (uuid)
- title: string
- description: string
- status: "todo" | "in-progress" | "review" | "done"
- priority: "low" | "medium" | "high" | "urgent"
- assigneeId: string → User
- creatorId: string → User
- dueDate: Date | null
- createdAt: Date
- updatedAt: Date

### Team
- id: string (uuid)
- name: string
- memberIds: string[] → User[]

## Features

1. 用户注册与登录 — email/password auth with bcrypt hashing and JWT sessions
2. Dashboard 概览 — task stats cards (total, in-progress, overdue), recent activity timeline
3. 任务 CRUD — create/edit/delete tasks with form validation, status dropdown, priority badges
4. 任务看板视图 — drag-and-drop Kanban board with status columns
5. 实时通知 — WebSocket push when tasks are assigned, status changed, or due date approaching
6. 团队管理 — invite members, assign roles, view team workload distribution
7. 搜索与过滤 — full-text search, filter by status/priority/assignee/date range
8. 管理后台 — user management, system settings, activity audit log

## Constraints

- Mobile-first responsive design
- Lighthouse performance ≥ 90
- Support: Chrome, Safari, Firefox (latest 2 versions)
- Language: zh-CN primary, en fallback
- Dark mode by default, light mode toggle available
