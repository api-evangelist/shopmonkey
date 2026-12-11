# Shopmonkey

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Shopmonkey is a cloud-based shop management platform for auto repair, tire, and powersports shops, covering estimates, work orders, customer communication, parts/inventory, scheduling, invoicing, and payments. Shopmonkey publishes a documented public API at developer.shopmonkey.io / shopmonkey.dev (base https://api.shopmonkey.cloud/v3). Despite being commonly assumed to be GraphQL, the confirmed public API is REST/JSON (v3), authenticated with a Bearer API key, covering 50+ resources - Work Orders, Customers, Vehicles, Parts/Inventory, Invoices/Payments, Appointments, Employees (Users), Locations, and Webhooks. No GraphQL endpoint, schema, or query/mutation language is documented anywhere on Shopmonkey's developer site. Enterprise accounts can also run the open-source Enterprise Data Streaming (EDS) server for near-real-time change data capture into a customer-controlled destination.

**Areas:** Auto Repair · Shop Management · Field Service Management · REST · Not GraphQL

## Shopmonkey on APIs.io

Everything profiled for Shopmonkey is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/shopmonkey/](https://apis.io/providers/shopmonkey/)** — or go straight to one of the APIs or properties below.

### APIs (9)

- [Shopmonkey Appointments API](https://apis.io/apis/shopmonkey/shopmonkey-appointments-api/) — Schedule, search, confirm, cancel, and update appointments.
- [Shopmonkey Customers API](https://apis.io/apis/shopmonkey/shopmonkey-customers-api/) — Create, update, search, and manage customer records, emails, and phone numbers.
- [Shopmonkey Employees API](https://apis.io/apis/shopmonkey/shopmonkey-employees-api/) — Manage Shopmonkey users (employees), roles, and the authenticated user's own profile.
- [Shopmonkey Inventory & Parts API](https://apis.io/apis/shopmonkey/shopmonkey-inventory-parts-api/) — Search the parts catalog, find compatible parts, and manage line-item assignments of parts/tires/labor.
- [Shopmonkey Invoices & Payments API](https://apis.io/apis/shopmonkey/shopmonkey-invoices-payments-api/) — Shared (customer-facing) invoices/PDFs on an order, and manual payment and refund entries.
- [Shopmonkey Locations API](https://apis.io/apis/shopmonkey/shopmonkey-locations-api/) — Manage shop location details for a multi-location company.
- [Shopmonkey Vehicles API](https://apis.io/apis/shopmonkey/shopmonkey-vehicles-api/) — Create, update, and look up vehicles, VIN/plate validation, year/make/model data, mileage, and tire-pressure logs.
- [Shopmonkey Webhooks API](https://apis.io/apis/shopmonkey/shopmonkey-webhooks-api/) — Register and manage webhook subscriptions for Shopmonkey events.
- [Shopmonkey Work Orders API](https://apis.io/apis/shopmonkey/shopmonkey-work-orders-api/) — Create and manage repair orders, order line items (services, parts, labor, fees, tires, subcontracts), authorizations, files, and PDFs.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Shopmonkey Webhooks](https://apis.io/asyncapis/shopmonkey/shopmonkey-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Shopmonkey Agentic Access](https://apis.io/agentic-access/shopmonkey/shopmonkey-agentic-access/)

#### JSON Schema (18)

The data models the API reads and writes.

- [Appointment](https://apis.io/schemas/shopmonkey/shopmonkey-appointment/)
- [AppointmentInput](https://apis.io/schemas/shopmonkey/shopmonkey-appointment-input/)
- [Customer](https://apis.io/schemas/shopmonkey/shopmonkey-customer/)
- [CustomerInput](https://apis.io/schemas/shopmonkey/shopmonkey-customer-input/)
- [Location](https://apis.io/schemas/shopmonkey/shopmonkey-location/)
- [LocationInput](https://apis.io/schemas/shopmonkey/shopmonkey-location-input/)
- [Order](https://apis.io/schemas/shopmonkey/shopmonkey-order/)
- [OrderInput](https://apis.io/schemas/shopmonkey/shopmonkey-order-input/)
- [Part](https://apis.io/schemas/shopmonkey/shopmonkey-part/)
- [Payment](https://apis.io/schemas/shopmonkey/shopmonkey-payment/)
- [PaymentInput](https://apis.io/schemas/shopmonkey/shopmonkey-payment-input/)
- [SignedInvoice](https://apis.io/schemas/shopmonkey/shopmonkey-signed-invoice/)
- [User](https://apis.io/schemas/shopmonkey/shopmonkey-user/)
- [UserInput](https://apis.io/schemas/shopmonkey/shopmonkey-user-input/)
- [Vehicle](https://apis.io/schemas/shopmonkey/shopmonkey-vehicle/)
- [VehicleInput](https://apis.io/schemas/shopmonkey/shopmonkey-vehicle-input/)
- [Webhook](https://apis.io/schemas/shopmonkey/shopmonkey-webhook/)
- [WebhookInput](https://apis.io/schemas/shopmonkey/shopmonkey-webhook-input/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Shopmonkey Context](https://apis.io/jsonld/shopmonkey/shopmonkey-context/)

#### Collections (10)

Postman and Open Collection request collections.

- [Shopmonkey API](https://apis.io/collections/shopmonkey/open-shopmonkey/)
- [Shopmonkey Appointments API](https://apis.io/collections/shopmonkey/open-shopmonkey-appointments-api/)
- [Shopmonkey Appointments Customers API](https://apis.io/collections/shopmonkey/open-shopmonkey-customers-api/)
- [Shopmonkey Appointments Employees API](https://apis.io/collections/shopmonkey/open-shopmonkey-employees-api/)
- [Shopmonkey Appointments Inventory & Parts API](https://apis.io/collections/shopmonkey/open-shopmonkey-inventory-parts-api/)
- [Shopmonkey Appointments Invoices & Payments API](https://apis.io/collections/shopmonkey/open-shopmonkey-invoices-payments-api/)
- [Shopmonkey Appointments Locations API](https://apis.io/collections/shopmonkey/open-shopmonkey-locations-api/)
- [Shopmonkey Appointments Vehicles API](https://apis.io/collections/shopmonkey/open-shopmonkey-vehicles-api/)
- [Shopmonkey Appointments Webhooks API](https://apis.io/collections/shopmonkey/open-shopmonkey-webhooks-api/)
- [Shopmonkey Appointments Work Orders API](https://apis.io/collections/shopmonkey/open-shopmonkey-work-orders-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Shopmonkey API Rules](https://apis.io/rules/shopmonkey/shopmonkey-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Shopmonkey Authentication](https://apis.io/security/shopmonkey/shopmonkey-authentication/)
- [Shopmonkey Domain Security](https://apis.io/security/shopmonkey/shopmonkey-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Shopmonkey Plans Pricing](https://apis.io/plans/shopmonkey/shopmonkey-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Shopmonkey Rate Limits](https://apis.io/rate-limits/shopmonkey/shopmonkey-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Shopmonkey Finops](https://apis.io/finops/shopmonkey/shopmonkey-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.shopmonkey.io/)
- [Documentation](https://shopmonkey.dev/overview)
- [Getting started](https://shopmonkey.dev/quickstart)
- [Pricing](https://www.shopmonkey.io/pricing)
- [Support](https://www.shopmonkey.io/help)
- [Blog](https://www.shopmonkey.io/blog/)
- [Terms of service](https://www.shopmonkey.io/legal/terms-of-service)
- [Privacy policy](https://www.shopmonkey.io/legal/privacy-policy)
- [GitHub](https://github.com/shopmonkeyus)

## API Evangelist rating

**Kin Score 23.2** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 30.4 |
| Contract governance | 13.6 |
| Operational transparency | 9.5 |
| Developer ergonomics | 31.0 |
| Access clarity | 6.4 |

**Agent readiness 27.9** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | documented (partial credit) |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/shopmonkey/](https://apis.io/providers/shopmonkey/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Shopmonkey: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/shopmonkey/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
