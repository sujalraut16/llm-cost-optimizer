# Development log

## Project status

The LLM Cost Optimizer was built as a custom Next.js and TypeScript application. It includes a reviewable workload form, plain-English intake with schema validation and manual fallback, deterministic cost math, public reports, dynamic Open Graph images, Neon storage, Resend email, rate limiting, and a daily LLM spend cap.

## Development timeline

The assignment was released on 2026-12-21. The actual development session started at 4:00 PM on 2026-12-23 and finished at 1:00 AM on 2026-12-24, with one hour taken for eating. The project therefore has eight active development hours across an overnight session. The repository history contains commits only on 2026-12-24; commit timestamps are not manipulated to represent the earlier portion of the session.

## CI status

The repository includes a GitHub Actions workflow at `.github/workflows/ci.yml`. It runs lint, TypeScript checking, tests, and a production build on pushes to `master`. The workflow was corrected from `main` to `master` after the repository's actual default branch was verified.

## Deployment

The public deployment is https://llm-cost-optimizer-beta-flame.vercel.app. The Vercel project is connected to the public GitHub repository and uses `master` as its production branch.

## Known limitations

- Real customer interviews have not been conducted and are marked honestly in `CUSTOMER_CONVERSATIONS.md`.
- The demo video link remains pending.
- Neon, OpenAI, and Resend environment variables still need to be configured on the deployed Vercel project for their full production integrations.
