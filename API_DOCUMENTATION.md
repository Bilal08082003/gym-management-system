# API Documentation

Base URL: `http://localhost:5005/api`; JSON. Except health/login, send `Authorization: Bearer <token>`. Roles: admin, staff, trainer.

| Method | Route | Access | Purpose |
|---|---|---|---|
| GET | `/health` | Public | API/database connection/name |
| POST | `/auth/login` | Public | Login and 8-hour token |
| GET | `/me` | Authenticated | Current staff identity |
| GET/POST | `/members` | All roles read; admin/staff write | Search or register member |
| PATCH/DELETE | `/members/:id` | Admin/staff update; admin deactivate | Edit/deactivate; active subscription blocks deactivate |
| GET/POST | `/plans` | All roles read; admin create | List/create membership tier |
| GET/POST | `/trainers` | All roles read; admin/staff create | Trainer directory |
| GET/POST | `/subscriptions` | All roles read; admin/staff create | List/start or renew member subscription |
| PATCH | `/subscriptions/:id/cancel` | Admin/staff | Cancel active subscription |
| GET/POST | `/attendance` | All roles read; admin/staff check in | Filter or record daily attendance |
| GET/POST | `/workouts` | All roles read; admin/trainer write | List/create workout program |
| PATCH | `/workouts/:id` | Admin/trainer | Update program |
| GET/POST | `/payments` | Admin/staff | List or record manual payment |
| PATCH | `/payments/:id/refund` | Admin | Mark receipt refunded |
| GET | `/dashboard` | All roles | Members, active/expiring subscriptions, attendance, trainers, revenue |
| GET | `/reports/memberships` | Admin | Monthly subscription count/value by day |

Subscription body `{member,plan,startsAt?}`; attendance `{member}`; workout `{member,trainer,title,focus?,sessionsPerWeek,notes?}`; manual payment `{member,subscription?,amount,method,memo?}`. Invalid requests return 400, auth/role failures 401/403, duplicates/conflicts 409, missing records 404. Payment values are internal ledger records; no provider is integrated.
