# clearpath-oauth-client

Public OAuth client metadata documents for the ClearPath TMS Report Builder connector
(`https://mcp.clearpathtms.com`). ClearPath supports [OAuth Client ID Metadata Documents](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/):
an app's `client_id` is the URL of a JSON file describing it, served from here by GitHub Pages.

| File | Client | Used by |
|---|---|---|
| `sec-morning-update.json` | SEC Morning Update (Google Apps Script) | private repo `sec-morning-update` |

These files hold no secrets and no TMS data: just a name and the allowed redirect URIs.
Every client is a public client using PKCE (`token_endpoint_auth_method: none`).
