# Development log

## Project status

The LLM Cost Optimizer was built as a custom Next.js and TypeScript application. It includes a reviewable workload form, plain-English intake with schema validation and manual fallback, deterministic cost math, public reports, dynamic Open Graph images, Neon storage, Resend email, rate limiting, and a daily LLM spend cap.

## Development timeline

The assignment was released on 2026-12-21. The repository was initialized and implemented on 2026-12-24. The current repository history contains one distinct commit date because the project was developed in one focused build session. The assignment's six-day build-log format is preserved in `BUILD_LOG.md`, with honest zero-hour entries for the days before work began.

## CI status

The repository includes a GitHub Actions workflow at `.github/workflows/ci.yml`. It runs lint, TypeScript checking, tests, and a production build on pushes to `master`. The workflow was corrected from `main` to `master` after the repository's actual default branch was verified.

## Deployment

The public deployment is https://llm-cost-optimizer-beta-flame.vercel.app. The Vercel project is connected to the public GitHub repository and uses `master` as its production branch.

## Known limitations

- Real customer interviews have not been conducted and are marked honestly in `CUSTOMER_CONVERSATIONS.md`.
- The demo video link remains pending.
- Neon, OpenAI, and Resend environment variables still need to be configured on the deployed Vercel project for their full production integrations.
