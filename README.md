# Familogue Website

Next.js website for Familogue.

## Local development

```bash
npm install
npm run dev
```

## Deploying

Merging to `main` publishes the site: Vercel's Git integration builds each merge and deploys it to production. Pull requests get a preview deployment. This replaces the manual-only deploys described in [ADR-0002](docs/adr/0002-static-rebuild-on-git-push.md).

To deploy by hand (for example, if Vercel blocks or misses a deploy), set `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` and `VERCEL_TOKEN` (`familoguesystems` account) in a gitignored `.envrc`, then:

```bash
vercel pull --yes --environment=production
vercel build --prod
vercel deploy --prebuilt --prod
```
