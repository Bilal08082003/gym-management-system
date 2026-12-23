# Testing

`npm.cmd test` in server runs HTTP health/auth/protection and the Atlas workflow when `MONGODB_URI` is set. `npm.cmd run test:db` directly runs the Atlas workflow: admin/staff/trainer login, report role denial, member/plan/trainer creation, subscription and duplicate prevention, attendance and duplicate-day rejection, trainer workout, payment recording/refund permissions, dashboard access, and synthetic cleanup. No collections are dropped. Run `npm.cmd run build` in client. Record actual commands/results in `TESTING_RESULTS.md`.
