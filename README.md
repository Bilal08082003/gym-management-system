# Forge Athletic Club — Gym Management

A responsive operations platform for member profiles, membership tiers and renewals, trainer directory, workout programming, attendance, expiry alerts, and manual payments. Seed records are synthetic.

## Stack and setup

React/Vite client; Node.js/Express API; Mongoose and MongoDB Atlas; JWT, bcryptjs, Zod.

1. Use Node.js 20 or newer.
2. Copy `server/.env.example` to `server/.env` and privately configure Atlas with database name `gym_management`, a random JWT secret, and demo password.
3. From `server`, run `npm.cmd install`, `npm.cmd run seed`, `npm.cmd start`.
4. Copy `client/.env.example` to `client/.env`; from `client`, run `npm.cmd install`, `npm.cmd run dev`.
5. Visit `http://localhost:5178`; API uses port 5005.

Accounts are `manager@forge.demo` (admin), `staff@forge.demo`, and `trainer@forge.demo`. Their generated demo password stays in ignored local `server/.env`; seed preserves existing passwords.

## Workflows and rules

Admins/staff add members and plans; a subscription derives its expiry from the selected plan. A member cannot receive a second overlapping active subscription. Daily check-in requires a current active subscription and can be recorded once per member per calendar day. Trainers and admins create workout plans. Staff can record payments; admins can mark recorded receipts refunded. Dashboard flags subscriptions expiring within 30 days.

Seed upserts 3 users, 10 members, 3 plans, 3 trainers, 4 subscriptions, one attendance, one workout, and one synthetic receipt without dropping collections.

## Security and limits

Passwords are bcrypt hashed; JWTs expire after eight hours. Helmet, explicit CORS, request-size limits, rate-limited login, role guards, and validated inputs are enabled. Payment records are manually recorded and are not processor confirmations. Expiry alerts are dashboard counters; email/SMS notifications are not configured. No public deployment.

See API and schema docs. Run `npm.cmd test`, `npm.cmd run test:db` in server and `npm.cmd run build` in client. See `TESTING_RESULTS.md`.
