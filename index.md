# Privacy Policy

**Last updated: 26 May 2026**

## Overview

This Privacy Policy describes how data is collected, used, and stored by this application ("the App"), a personal productivity and health dashboard developed by the operator for individual, private use.

The App integrates with third-party services including WHOOP, Anthropic Claude, and (optionally) calendar providers to support personal habit tracking, sleep analysis, and productivity workflows.

## Scope

The App is operated as a personal tool and is not offered as a commercial service to other users. All data processing occurs for the sole benefit of the individual operator.

## Data Collected

The App may collect and process the following categories of data:

- **WHOOP biometric data**: sleep, recovery, strain, heart rate, HRV, and related metrics retrieved via the official WHOOP API
- **User-provided inputs**: habit completions, manual notes, business metrics, and reflections entered by the operator
- **Authentication tokens**: OAuth access and refresh tokens required to communicate with third-party APIs

## How Data Is Used

Data is used exclusively to:

- Display personal dashboards and analytics
- Generate daily and weekly summaries
- Provide context to AI-driven coaching prompts (e.g., Anthropic Claude API)
- Calculate trends, streaks, and correlations across personal metrics

## Data Storage

All data is stored:

- On the operator's local device, or
- In databases controlled by the operator (e.g., self-hosted PostgreSQL or Supabase)

No data is sold, rented, or shared with any third party outside the explicit API integrations the operator has authorized.

## Third-Party Services

The App communicates with the following third-party services. Their respective privacy policies apply to data they receive:

- **WHOOP**: https://www.whoop.com/privacy/
- **Anthropic**: https://www.anthropic.com/legal/privacy
- **Google (optional, for calendar)**: https://policies.google.com/privacy

## Data Retention

Data is retained for as long as the operator wishes. The operator may delete any stored data at any time, including revoking access tokens via the respective third-party service settings.

## Security

Reasonable measures are taken to secure stored data, including:

- Encryption of credentials at rest
- Local-only storage where feasible
- Use of environment variables for API keys (never committed to source control)

## User Rights

As the sole user of this application, the operator retains full control over all stored data and may export, modify, or delete it at any time.

## Contact

For questions regarding this Privacy Policy, contact:

**info@noblessio.de**

## Changes to This Policy

This Privacy Policy may be updated periodically. The "Last updated" date at the top of this document reflects the most recent revision.
