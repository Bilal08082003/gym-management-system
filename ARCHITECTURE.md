# Gym Management System Architecture

A member and facility operations system using React/Vite, Express/Mongoose, and separate Atlas database `gym_management`.

## Modules

- Admin, staff, and trainer authentication.
- Member profiles; membership plans, subscriptions, renewals, expiry alerts, and manual payments.
- Trainer profiles, workout plans, daily attendance.
- Dashboard and membership/revenue analytics.

## Rules

- Email/member number uniqueness and validated dates/amounts.
- Attendance is unique per member per calendar day.
- Only active subscriptions can receive attendance; subscription expiry/status is checked at request time.
- Payment records are manual ledger entries; no gateway settlement is claimed.
- Synthetic demo records only.

## Work packages

Architecture/schema; auth/roles; member/plan/trainer management; subscription/renewal; attendance/workouts; payment records/expiry alerts; dashboard/reports; responsive UI; seed; Atlas tests; docs/audits; GitHub publication.
