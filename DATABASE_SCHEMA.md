# Database Schema

Database `gym_management`; Mongoose collections have timestamps.

- `gymusers`: unique email, hidden bcrypt hash, admin/staff/trainer role, active.
- `gymmembers`: unique member number/email, name, contact, joined date, active.
- `membershipplans`: name, duration days, price, description, active.
- `gymtrainers`: unique email, contact, specialty, active.
- `gymsubscriptions`: member/plan/staff refs, start/expiry, active/expired/cancelled state, amount.
- `gymattendances`: member, normalized day, check-in time, staff ref; unique index on member/day.
- `gymworkouts`: member/trainer refs, title/focus/frequency/notes, active.
- `gympayments`: unique receipt, member/subscription refs, amount, method, recorded/refunded state, memo, staff ref.

All relationships use ObjectIds. Attendance requires a subscription active at check-in; date and duplicate restrictions are enforced server-side.
