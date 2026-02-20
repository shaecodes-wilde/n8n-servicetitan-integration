# n8n ServiceTitan Integration

> Production-grade n8n workflows for ServiceTitan CRM — covering data sync, job approvals, job note alerts, and automatic job completion. Built for HVAC, plumbing, and electrical contractors.

## Workflows Included

| File | Description |
|---|---|
| `portal-servicetitan-sync.json` | Syncs job and customer data between ServiceTitan and an external portal/database |
| `portal-servicetitan-approval.json` | Approval flow for portal-initiated changes before they're written back to ServiceTitan |
| `portal-servicetitan-error-handler.json` | Centralized error handling and retry logic for ServiceTitan API failures |
| `servicetitan-job-notes-alert.json` | Monitors jobs for missing or incomplete notes and fires alerts |
| `servicetitan-auto-complete-jobs.json` | Automatically marks jobs as complete when all completion criteria are met |

## Tech Stack

- **n8n** (self-hosted recommended for ServiceTitan API compliance)
- ServiceTitan API v2 (OAuth2 + App Key)
- Environment variables for all credentials (no hardcoded secrets)

## Setup

1. **Import the workflows** into n8n
2. **Create a `.env` file** (see `.env.example`) with your ServiceTitan credentials
3. **Configure n8n** to load the environment variables (pass them via Docker `-e` flags or your host config)
4. **Activate** each workflow in the order listed above (error handler first)

## Environment Variables

```bash
ST_CLIENT_ID=your_client_id_here
ST_CLIENT_SECRET=your_client_secret_here
ST_APP_KEY=your_app_key_here
ST_TENANT_ID=your_tenant_id_here
```

These are referenced as `$env.ST_CLIENT_ID` etc. directly in the workflow nodes — no n8n credential store needed.

## Getting ServiceTitan API Access

1. Log into [ServiceTitan Developer Portal](https://developer.servicetitan.io/)
2. Create an App and get your `Client ID`, `Client Secret`, and `App Key`
3. Request API access for your tenant from your ServiceTitan account manager

## Workflow Architecture

```
Error Handler (import first — other workflows call this on failure)
    ↑
Sync Workflow → Approval Workflow
                    ↓
             Auto-Complete + Note Alert (run independently on schedule)
```

## Notes

- All workflows use `$env.*` for credentials — safe to commit, no secrets in JSON
- The error handler uses n8n's built-in error trigger and can route to Slack, email, or a logging endpoint
- Designed for use with a custom portal but adaptable to any integration
