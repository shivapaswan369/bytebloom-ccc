# Security Status

**Prototype only. Do not use this static demo for real shared accounts or sensitive personal data.**

LocalStorage can be edited by the user and is not a secure database. Scores and progress are local and can be manipulated. There is no authentication, cloud database, authorization layer, server-side score validation or rate limiting.

## Current client-side features
- A date-specific Daily CCC Contest is loaded from a static JavaScript file. Its timer, answer submission and score run in the browser; they are not server-authoritative or tamper-proof.
- A 100-question, 90-minute timed MCQ mock is available. It is not a complete NIELIT-format simulation because True/False items are not yet in the bank.
- Profile name, avatar, attempts and leaderboard records remain in browser localStorage. There is no shared leaderboard or cross-device sync.

## Not implemented yet
- No student account/login system or server-side login history.
- No secure shared leaderboard or cloud-sync progress.
- No admin dashboard or server-side authorization.
- No server-side score validation, anti-abuse rate limiting or secure contest submission.

## Production plan
- Use Supabase Auth or a comparable managed authentication provider.
- Store profiles, attempts and leaderboard totals in a database with row-level security (RLS).
- Validate allowed test IDs, answer submissions and scores on the server/Edge Function.
- Expose only limited public profile data (username/avatar/aggregate score).
- Never put service-role keys or database admin secrets in browser code.
- Add input validation, rate limiting, backups and a retention/cleanup policy.
- Keep HTTPS and review external dependencies.
