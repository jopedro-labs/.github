# Privacy Policy

**Last Updated:** 2027-01-01

This Privacy Policy applies to personal automation tools and applications maintained under the
**jopedro-labs** organization that use Google OAuth2 integrations (including Google Drive
synchronization and, where explicitly enabled by the user, Gmail workflow automation).

## Scope of Google OAuth2 Integrations

When authorized by the user through Google OAuth2, access is strictly limited to the user's own
personal Google account and covers only the scopes explicitly enabled for the active tool:

- **Google Drive synchronization:** Limited to user-authorized application data, including local
  database files synchronized for backup and cross-device continuity, user-managed JSON
  configuration files, and generated local reports or summaries.
- **Gmail workflow automation (optional):** When explicitly enabled by the user, limited to
  user-configured label reconciliation, inbox triage, and non-destructive workflow processing
  within the user's own Gmail account.
- **Strict data boundary:** No contacts, calendar data, or unrelated Google Drive files or
  messages outside the user's explicit configuration are intentionally accessed, indexed, or
  collected.

## Google API Services User Data Policy

Use and transfer to any other app of information received from Google APIs will adhere to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## Storage and Retention Boundaries

- **User-controlled storage:** All synchronized and processed data remains exclusively within
  the user's local environment and the user's own Google account.
- **No external developer servers:** The maintainer operates no third-party backend, telemetry
  service, or cloud database that receives, stores, or processes user data.
- **Retention and deletion:** Data is retained only for as long as the user keeps it locally or
  in their Google account. Users may delete synchronized files at any time and revoke OAuth2
  permissions directly at
  [Google Account Permissions](https://myaccount.google.com/permissions).
- **Local credentials:** OAuth2 client credentials and tokens remain under the user's local
  control. See [SECURITY.md](./SECURITY.md) for credential handling responsibilities and
  vulnerability reporting.

## No Third-Party Sale or Advertising Sharing

- User data accessed through Google OAuth2 is never sold, rented, traded, or transferred to
  third parties.
- User data is never used for advertising, behavioral profiling, or third-party analytics.
- Data transmission occurs solely between the user's local runtime and Google APIs under the
  user's authorized OAuth2 session.

## Contact

For privacy questions or policy inquiries regarding **jopedro-labs** repositories, contact
[@JoPedro15](https://github.com/JoPedro15) on GitHub.
