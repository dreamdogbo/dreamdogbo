## Curtis DOGBO

**Senior Backend Engineer — PHP / Symfony.** Abidjan, Côte d'Ivoire (UTC+0). Open to 100% remote work.

Ten years of continuous Symfony experience, from version 2 to version 7. I design, build and operate
production platforms where uptime, security and data integrity actually matter — including national
public-sector systems.

---

### What I work on

**Long-lived Symfony platforms.** Since 2016 I have maintained the national petroleum-transport
equalisation platform of Côte d'Ivoire ([perequaci.com](https://www.perequaci.com)) — monthly declarations,
equalisation-rate computation, reimbursement control and treasury for every fuel distributor in the country.
I led its Symfony 2 → 5.4 migration with no service interruption; legacy bundles still run in production and
are modernised incrementally with Rector. I recently made its commission-reconciliation worker
**up to 10× faster** by caching external API calls, replacing N+1 queries with Doctrine `JOIN FETCH`,
and removing blocking waits.

**SaaS products.** A RegTech platform producing CIMA insurance regulatory filings (Symfony, mandatory TOTP
2FA, PHPStan/PHPUnit/PHP-CS-Fixer, deployed on a self-hosted PaaS). A Symfony 7 subscription platform with a
live mobile-payment integration. A multi-organisation, white-label helpdesk and observability platform.

**APIs and security.** JWT authentication, per-route RBAC, OpenAPI/Swagger documentation that filters itself
according to the caller's permissions, CSRF protection, account lockout, tiered rate limiting, uploads served
outside the web root, HMAC-verified printed documents, full audit trails, and written secret-rotation runbooks.

**Data and AI.** An ETL platform unifying a Drupal 10 JSON:API and an InvenioRDM repository into a single
REST API — Airbyte → PostgreSQL → dbt → PostgREST — currently exposing **1,592 resources**, with a
self-hosted Dify assistant on the curated layer, placed behind an abstraction interface so the AI engine
stays replaceable. Also speech processing (neural Silero VAD) and acoustic modelling for an open-source
Ébrié text-to-speech system.

---

### Public repositories

| Repository | What it is |
|---|---|
| [**domainwatch**](https://github.com/dreamdogbo/domainwatch) | Symfony 6.4 domain-monitoring app — WHOIS, DNS, SSL and HTTP uptime, health dashboard, e-mail and webhook alerts, revocable API keys, encrypted secrets, audit log, Messenger workers, full Docker stack. Ships with a written self-audit of its own technical risks and a prioritised remediation plan. |
| [**audio-stretcher**](https://github.com/dreamdogbo/audio-stretcher) | Stretches spoken audio to an exact target duration (±10 ms) without altering the voice, by expanding silences only. Neural Silero VAD with WebRTC and energy fallbacks, log-weighted silence allocation at phrase boundaries, constant-power crossfades. |

Most of my work is in private repositories (client and public-sector platforms). I am happy to walk
through any of it on a screen share.

---

### Stack

`PHP 8.1–8.3` · `Symfony 2 → 7` · `Doctrine ORM` · `Twig` · `Messenger` · `API Platform-style REST + JWT`
`Python` · `Django / DRF` · `PostgreSQL` · `MySQL` · `MariaDB` · `Airbyte` · `dbt` · `PostgREST`
`Docker` · `Docker Compose` · `Coolify` · `Nginx` · `Cloudflare` · `Linux`
`Drupal 10/11` · `Drupal Commerce` · `InvenioRDM`
`PHPUnit` · `PHPStan` · `PHP-CS-Fixer` · `Rector` · `Git flow`

---

📧 [dogbo.curtis@gmail.com](mailto:dogbo.curtis@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/curtis-dogbo)
