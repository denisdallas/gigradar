# Contributing to GigRadar

Thanks for considering a contribution.

## Before you start

- Check the open issues and pull requests, or open an issue to discuss a larger change.
- Keep paid opportunities separate from unconfirmed business prospects; the product depends on that distinction.
- Never commit local environment files, credentials, Supabase service-role keys, Groq keys, or real notification topics.
- Use your own development services and data. The deployed workspace is intended for personal use and must stay protected.

## Local setup

Requirements: Node.js 22.12 or newer and pnpm 11.

```sh
pnpm install
cp .env.example .env.local
pnpm dev
```

Apply the Supabase migration listed in the README to your own development project before running discovery. Add only development credentials to `.env.local`; do not share production credentials in issues or pull requests.

## Validation

Before opening a pull request, run:

```sh
pnpm typecheck
pnpm test
pnpm build
```

GitHub Actions runs the same checks for pushes to `main` and pull requests.

## Pull requests

- Use a focused branch and describe the user-visible or operational change.
- Include the checks you ran and note any integrations you could not verify.
- Include screenshots for interface changes.
- For database changes, include a forward-only migration and explain how existing data is handled.
