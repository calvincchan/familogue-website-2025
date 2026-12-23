# Full static rebuild on deploy replaces ISR + revalidation webhook

Content changes infrequently (weeks to months), and the revalidation webhook was the only attack surface requiring a shared secret. Each content change is published by a full static rebuild. A rebuild takes ~40 s, under a 2 min ceiling. The latency trade-off (seconds with ISR vs. under 2 min with full rebuild) is accepted given the update cadence. Eliminating the webhook removes the security surface entirely.

## Consequences

On-demand cache invalidation (`revalidatePath` / `revalidateTag`) was not adopted — it still requires a webhook, trading one attack surface for another with no meaningful latency benefit at this content volume.

Vercel's Git integration is used. Merging to `main` publishes the site: Vercel builds each merge and deploys it to production. Pull requests get a preview deployment. Manual deploys with the Vercel CLI are the fallback (see README).

Updated 2026-12-22: this ADR used to say that the Git integration was not used and that production deploys were manual, because Hobby blocks auto-deploy when the commit author doesn't match the Vercel account. In practice, merges to `main` were deploying, and we decided to keep that.
