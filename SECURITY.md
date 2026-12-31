# Security policy

## Reporting a vulnerability

Do not open a public issue for a security problem.

Write to hello@faxforagents.com with what you found, how to reproduce it and what an attacker could
do with it. We answer within 72 hours and keep you informed until it is fixed.

## Scope

In scope: this repository, the client libraries and tools published by the `faxforagents`
organization, and the `api.faxforagents.com` and `mcp.faxforagents.com` services.

Out of scope: findings that need a compromised machine or a leaked API key you already hold. Also out
of scope: rate limit exhaustion of your own key, and scanner output without a demonstrated impact.

## Handling your API key

Keys look like `ffa_live_...` and `ffa_test_...`. A live API key spends your prepaid wallet.

- Keep keys in environment variables, never in source control.
- The official clients read `FAXFORAGENTS_API_KEY` and send it to `api.faxforagents.com` only.
- Rotate an exposed key at once with `POST /v1/api-keys/{key_id}/rotate`. The old API key keeps working
  for 24 hours so a deploy can catch up, then stops.
- Give an agent a key of its own with the scopes it needs and nothing more. An agent's API key can never
  carry `approval:decide`, `key:admin`, `policy:admin`, `agent:admin`, `billing:write` or
  `webhook:admin`.

## Dependency advisories (checked 23 Dec 2026)

The published node has no runtime dependencies. Its one peer is `n8n-workflow`, which the n8n host supplies.
Everything below is in the lock only for building, linting and type checks. The community lint bans
`overrides`, and Dependabot's own security updates for these could not resolve. Each alert is dismissed as a
tolerable risk with its reason.

From the `n8n-workflow` peer (n8n-workflow 2.46.5 in the lock):

- axios 1.20.0, pinned exactly by n8n-workflow 2.46.5 (GHSA-6746-99mh-37fc and GHSA-26pv-57r2-4g6r,
  fixed in 1.21.0 and 1.22.0). Every other axios copy in the lock is 1.22.0.
- semver 7.7.3, pinned by `@n8n/utils` 1.53.1 under it (GHSA-rfgr-cjwv-66j6, fixed in 7.8.6).
- zod 3.25.76, from `@n8n/expression-runtime` 0.37.5 under it (GHSA-mrhx-c7xc-m3w5, fixed in 4.6.6). The
  LangChain packages under `@n8n/node-cli` hold the same copy.

In production the n8n host loads its own copy of these, never one from this package.

From `@n8n/node-cli` 1.8.0, the build and lint tool:

- uuid 10.0.0 under `@langchain/classic` and `@langchain/community` in its AI SDK (GHSA-w5hq-g745-h8pq).
- minimatch 10.2.6 under typescript-eslint 8.70.0 and `@oclif/core` (GHSA-g3hv-75wg-m249 and
  GHSA-c859-jr93-m5j4).
- domutils 3.2.2 and css-what 7.0.0 under `@n8n/eslint-plugin-community-nodes` 1.8.0, through css-select 6
  (three domutils advisories and GHSA-4x64-245j-54h4). css-select 6 calls `isTag`, which domutils 4 dropped.
- glob 11.1.0 under rimraf 6.0.1 (GHSA-ph72-6qx5-m2gq, fixed in 15.0.5 only). `@n8n/node-cli` pins that
  rimraf exactly in every release up to 1.8.1 and 0.59.18. rimraf 6.1.6 and later use a patched glob, so
  this clears when node-cli moves its pin. Added 31 Dec 2026.

The lock was refreshed within its ranges on 23 Dec. The minimatch under eslint 10.17.0 went from 11.0.9 to
11.0.22, which clears GHSA-3924-r96c-gp9w. The semver under `@oclif/core` went from 7.8.5 to 7.8.6.
On 31 Dec `npm update minimatch` moved the two copies under eslint and `@eslint/config-array` from 11.0.22
to 11.0.31, which clears GHSA-p9q2-3w37-w9wr.
