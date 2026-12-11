# eCore extension for Gemini CLI

The official [eCore](https://ecoreservice.com) extension for [Gemini CLI](https://geminicli.com). It connects Gemini to eCore's hosted MCP server so you can find B2B companies and contacts, get verified emails and direct dials, validate email lists and check for job changes, right from the terminal.

Publisher: eCore Services LLC

## Install

```bash
gemini extensions install https://github.com/eCore-Services-LLC/ecore-gemini-extension
```

Then start Gemini CLI and sign in:

```
/mcp auth ecore
```

A browser window opens. Sign in to eCore with email and password, Google or Salesforce, and approve access. You don't need an API key. If you don't have an account yet, you can create a free one on the sign-in page; new accounts start on the Community plan with starter credits.

Sign-in uses a localhost redirect, so run it on a machine with a browser (not over a headless SSH session).

## Things to try

- "Find VPs of Sales at fintech companies in the UK with 201-500 employees."
- "Get a verified email and phone for Jane Doe at Contoso."
- "Has John Smith changed jobs?"
- "Validate these emails and tell me which ones will bounce."
- "How many eCore credits do I have left?"

## Tools

The authoritative list is whatever the server returns from `tools/list`.

| Area | Tools |
| --- | --- |
| Prospecting | `contacts_search`, `companies_search`, `contacts_unlock` |
| Enrichment | `email_enrich`, `phone_enrich`, `contact_enrich`, `profile_enrich` |
| Bulk enrichment | `enrich_layers`, `enrich_job_start`, `enrich_job_status` |
| Email validation | `emails_validate`, `emails_validate_results` |
| Email finding | `email_search`, `email_search_preflight`, `start_email_search`, `email_search_results` |
| Job changes | `job_change_check`, `job_change_check_batch`, `job_change_check_results` |
| Account | `account_usage`, `suppression_lists_get`, `feedback_submit` |

## Credits

Searching is free. Unlocking contacts, enrichment, email finding, validation and job-change checks spend the signed-in user's eCore credits. Gemini is instructed to confirm before paid actions on more than a few records.

## Uninstall and sign out

```bash
gemini extensions uninstall ecore
```

OAuth tokens are stored in `~/.gemini/mcp-oauth-tokens.json`. To revoke access, contact eCore support.

## Support

- Website: https://ecoreservice.com
- Support: https://ecoreservice.com/contactus
- Privacy policy: https://ecoreservice.com/privacy-and-policy
- Terms: https://ecoreservice.com/terms-conditions
