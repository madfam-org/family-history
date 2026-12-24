# Honest status

> Last Updated: 2026-12-05

This is the only list of what works. When behaviour changes, update this file in the same PR.

## Launch status

**Incubating.** Platform onboarding and the first signed image pins are pending. The
[deployment manifest](../infra/k8s/production/kustomization.yaml) still uses placeholder digests,
and [the deploy workflow](../.github/workflows/build-deploy.yml) is manual dispatch only. The
public brand and a signed-in client verification are pending.
[Deployment plan](./DEPLOYMENT.md).

The MADFAM ERP lists Family History as a secondary service marked «Próximamente», with no
destination. This records the project in the catalog without granting access or connecting
family data. The source repository and all its examples use synthetic data. Real family
records and information about living people belong inside authenticated, authorized family
spaces. [Privacy rules](./PRIVACY.md).

## Capabilities on `main`

**Exists and is tested**

- **Genealogy domain library** (`family_history.domain`, standard library only):
  - GEDCOM 7 dates, with forgiving Spanish input («hacia 1890») and Spanish/English display;
  - the Mexican name model, with search folding and nickname (hipocorístico) variants;
  - the 110-year living rule, privacy sensitivity classes, the event vocabulary;
  - kinship labels in Spanish and English, compadrazgo;
  - a deterministic synthetic family generator.
- **GEDCOM engine** (`family_history.gedcom`):
  - GEDCOM 7.0 reading, strict or tolerant;
  - GEDCOM 5.5.1 import with an upgrade report;
  - deterministic 7.0 and 5.5.1 writers;
  - hardened GEDZIP;
  - mappings for Mexican names, padrinos and events, with four documented `_FH_` extension tags.
- **API service:**
  - Janua RS256 sign-in with scopes and an early-access allowlist;
  - row-level security forced on every table;
  - v1 create/read/update for spaces, people, relationships, events, places, sources, citations
    and assertions;
  - the waitlist endpoint, which remains disabled for collection;
  - the [generated OpenAPI contract](../packages/contracts/openapi.json). On 2026-12-05,
    [#63](https://github.com/madfam-org/family-history/pull/63) documented the existing
    Janua bearer requirement on 26 v1 operations. `GET /health`, `GET /ready` and
    `POST /v1/waitlist` are the three operations without a bearer requirement. Token,
    scope and early-access behavior were preserved.
- **Web app:**
  - a Spanish-first landing, noindex by default, with structured data matching its FAQ;
  - a Janua sign-in app shell: families, people, person page, account settings.
- **Platform:** full CI gates and repo guards, Enclii and Kubernetes manifests, and a build
  workflow that only runs on manual dispatch.

**Does not exist yet**

- **MCP server.** The [planned read-only-first stdio design](./ARCHITECTURE.md#runtime)
  uses the API's OpenAPI contract. The repository has no `family_history.mcp` entry point
  or OpenAPI operation for the pure GEDCOM date library. Future tools must preserve
  the same family-space access and privacy boundary as the API.

- **Wiring between the library and the API.** Dates are stored as GEDCOM text with no computed
  bounds or display. Living status is not computed from events. There are no kinship,
  compadrazgo or search-variant endpoints.
- **GEDCOM import and export, and the full export.**
- **The family-tree view,** the relationship editor, media, stories and interviews.
- **Waitlist collection.** It stays off until the privacy notice is reviewed by counsel.
