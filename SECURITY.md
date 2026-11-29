# Security policy

## Reporting a vulnerability

Please report privately through GitHub:
**Security → Report a vulnerability** on this repository
(https://github.com/chanchalvdev/threat-RAG/security/advisories/new).

Include steps to reproduce. You can expect an acknowledgement within 3 working
days and an update on the fix within 14 days.

## In scope

- Prompt injection that gets past the guardrails, especially through retrieved
  documents or tool output
- Tool calls the agent should not be able to make, or data leaving through them
- Credentials or secrets reaching answers, reports or logs
- Authentication and rate-limit bypasses in the API

## Supported versions

Only the latest commit on `master` receives security fixes.
