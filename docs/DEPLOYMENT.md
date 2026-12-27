# Deployment checklist

- [ ] Cloudflare account created and Workers AI enabled.
- [ ] API token created with least-privilege Workers deployment permissions.
- [ ] GitHub Actions secret `CLOUDFLARE_API_TOKEN` added.
- [ ] GitHub Actions secret `CLOUDFLARE_ACCOUNT_ID` added.
- [ ] Push to `main` or run the Deploy workflow.
- [ ] Confirm the Worker at `https://cloudflare-free-agent.<subdomain>.workers.dev`.
- [ ] Add authentication and rate limiting before sharing publicly.

The workflow cannot deploy until both secrets are configured. Never put secrets in source files.
