# Sentry backlog batch — analysis and fixes for 21 NX tickets

## Summary

Fix the 21 unassigned, Backlog, "Sentry:"-prefixed tickets in the Nexus (NX) project: NX-8082, NX-8084, NX-8085, NX-8159, NX-8160, NX-8161, NX-8162, NX-8163, NX-8164, NX-8165, NX-8166, NX-8167, NX-8168, NX-8169, NX-8170, NX-8171, NX-8172, NX-8173, NX-8174, NX-8175, NX-8176. Each ticket carries its own problem statement, root cause with file:line references, fix approach, and acceptance criteria; this plan adopts those as the per-ticket design and adds the batch-level decisions: prioritization, PR grouping, implementation order, validation, and the boundaries of what a PR can settle.

## Decisions (from the requester, December 16, 2026)

- Repos: add kamion-server, netsuite-integrator, alice, and loadsmart-fap to the run so code can be verified and PRs opened.
- PR grouping: hybrid — one hygiene PR for the noise/log-level fixes, one PR per risky behavioral change.
- Ordering: by Sentry event volume, with NX-8159 pulled forward for the January 31 IFTA filing deadline, and NX-8082 / NX-8169 flagged by severity.
- Scope: plan all tickets now, implement tier by tier with clean stopping points.
- NX-8085 is included in the batch (it was missing from the original candidate set).

## Prioritization

Event counts below are the counts quoted in each ticket's description at ticket-writing time. This environment has no Sentry API, so counts are not live; they are decision-grade for ordering, not for reporting.

| Tier | Tickets | Basis |
| --- | --- | --- |
| 0 — deadline | NX-8159 | Q4 2026 IFTA returns are due Jan 31; the report fails today for orgs with Indiana miles. |
| 1 — noise block (one hygiene PR) | NX-8175, NX-8171, NX-8174, NX-8084, NX-8176, NX-8167 (logging part), NX-8085, NX-8165 (error-message part) | Highest combined alert volume: 2BN 279 events/7d (140k since 2023), 2DB 216/7d (3BN 14.6k since March), 63, 66+, 20 alerts, 322/30d, plus the BIP decode pattern. One PR because the fixes share the same shape: expected conditions and client errors answered or logged at the right level. |
| 2 — high-volume behavioral | NX-8164, NX-8160, NX-8165, NX-8161, NX-8162 | 865 events and stuck invoices; 406 hourly failures Dec 1–16; 14k since Sep 2024 (driver pay missing); 203/7d on the book endpoint; 170/7d with message loss and duplication. |
| 3 — medium | NX-8082 (severity flag: production crash-loop risk, 1,085 fatal events since 2023), NX-8163, NX-8166, NX-8170, NX-8168 | 503 staging events + the Dec 9 production crash; 315 events and ~9 PODs lost per day; 29/7d; 20; 4 events but active invoice loss. |
| 4 — low count / severity | NX-8169 (severity flag: driver PII in error events), NX-8172, NX-8173 | PII exposure does not wait for volume; the other two are 3 alerts each. |

Clean stopping points: after Tier 1 (noise silenced), after Tier 2 (the five highest-impact behavioral fixes delivered), after Tier 3, and at the end.

## PR plan

16 draft PRs across 4 repositories. kamion-server PRs are prefixed K, netsuite-integrator N, alice A, loadsmart-fap F.

| PR | Repo | Tickets | Character |
| --- | --- | --- | --- |
| K1 | kamion-server | NX-8175, NX-8171, NX-8174, NX-8084, NX-8176, NX-8167 (logging), NX-8085, NX-8165 (error message) | Hygiene: log levels, 4xx mapping for user input, client error-body handling. One commit per ticket, titled with the ticket key. |
| K2 | kamion-server | NX-8082 | Behavioral: startup JWKS fetch is no longer fatal. |
| K3 | kamion-server | NX-8159 | Behavioral: IFTA importer tolerates date-suffixed state names and fails loudly. |
| K4 | kamion-server | NX-8160 | Behavioral: Pilot fuel parser splits on the file's real separator and skips bad rows. |
| K5 | kamion-server | NX-8161 | Behavioral: book endpoint error handling (Kraken context, 4xx passthrough, conflict lookup). |
| K6 | kamion-server | NX-8162 | Behavioral: SQS consumer visibility timeout and per-shipment error isolation. |
| K7 | kamion-server | NX-8165 (daily) | Behavioral: statement pay type handling — gated on the product decision below. |
| K8 | kamion-server | NX-8166 | Behavioral: tasks list skips a segment when the Compass mileage call fails. |
| K9 | kamion-server | NX-8169 | Behavioral: stop sending driver personal data in error events. |
| K10 | kamion-server | NX-8170 | Behavioral: validate the accounting insight date range. |
| K11 | kamion-server | NX-8172 | Behavioral: add-org flow registers in Alice and BIP with the dispatcher's details. |
| K12 | kamion-server | NX-8173 | Three small fixes in one PR (inverted error check, date format, double unescape), one test each. |
| N1 | netsuite-integrator | NX-8164 | Behavioral: retry `UNIQUE_CUST_ID_REQD` once with a suffixed name. |
| N2 | netsuite-integrator | NX-8168 | Behavioral: shipper invoice events that arrive before their shipment are not lost. |
| A1 | alice | NX-8163 (Alice part) | Behavioral: SMS POD download verifies the response status; failed downloads create no document and send no thank-you text. |
| F1 | loadsmart-fap | NX-8163 (FAP part) | Behavioral: a Loop 400 on `POST /v1/artifacts/` fails on the first attempt; 429 and 5xx stay retried. F1 merges after or with A1. |

Mechanics: K1 opens as a draft when its first two members (NX-8175, NX-8171) are implemented, receives one commit per member in ticket order, and is marked ready when its last member (NX-8085) lands. Every other PR opens when its ticket's turn comes in the tier order.

## Implementation order

Within each tier, tickets are implemented in the order below (event-volume order, per the requester's rule).

1. **NX-8159** (K3): strip a trailing date from state names in the importer (`modules/cronjobs/ifta.go:469`); fail the import loudly when a state name does not map; fix the stored Q4 2026 Indiana row.
2. **NX-8175** (K1): remove the duplicate error log in `keeptruckin/breadcrumbs.go:40-43`; treat `ErrInvalidGrant` as an auth error in `IsAuthError` (`keeptruckin/client/client.go:45`, `:288`); check HTTP status before JSON decode in the Motive token refresh (`:274`); log Motive 5xx at warning with a metric; log WEX `Invalid login` at warning.
3. **NX-8171** (K1): `checkStatusCode` returns the HTTP status when the body is empty or not JSON (`modules/integrations/loadsmartv2/client/client.go:126-130`); `CreateShipmentEvent` treats 204 as "late reason required" at warning; 401/403 logged at warning with the shipment UUID and the driver's Alice UUID.
4. **NX-8174** (K1): log the login-sync failure at warning with email and organization ID (`modules/auth/auth_controller.go:459`); remove the duplicate error log at `:567`; keep the user's email out of the returned error.
5. **NX-8084** (K1): return 4xx without a Sentry report for the two user-input conditions; treat the QuickBooks duplicate DocNumber as a user-facing 4xx; log one-off connection resets at warning and retry where idempotent.
6. **NX-8176** (K1): at the twelve listed sites, return the right 4xx (or 401) with a clear message, or log at warning where the request already answers 4xx; log at Error only when a real 5xx failure occurs.
7. **NX-8167** (K1, logging part): log the Peruse response body and the organization ID on classification failure (`peruse/client/classify_and_extract.go:63-65`).
8. **NX-8085** (K1): BIP client `checkStatusCodes` returns the HTTP status and the first part of the raw body when JSON decoding fails.
9. **NX-8165** (K1 part): include the rejected payment type value in the statement-pay error message. The `daily` handling itself stays in K7.
10. **NX-8164** (N1): on `UNIQUE_CUST_ID_REQD`, retry the upsert once with the name plus a short suffix from the external id, in the one place all four entity tasks build `entityId` (or in each of `shipper.py`, `carrier.py`, `factoring_company.py`, `shipper_credit_line.py` if no shared place exists); never retry with the identical payload.
11. **NX-8160** (K4): Pilot parser (`modules/fuel/pilot_flying_parser.go:44`) splits each line on `|` instead of using CSV quote handling; a row with the wrong field count is skipped with a warning, the way `parseColumns` already skips bad values (`:131-140`).
12. **NX-8165** (K7): support or reject `daily` statement pay (`modules/statements/models/statement_pay.go:42`) — only after the product decision below; if unanswered when its turn comes, K7 is skipped and the decision is re-asked at delivery.
13. **NX-8161** (K5): the book handler passes `requestToKrakenContext(r)` like the other loadboard handlers (`loadboards/http/loads.go:205` vs `:29`, `:71`, `:147`); `ErrUnexpectedResponseStatusCode` maps to its HTTP status the way `offers.go:105-108` does; the extra error log in `AcceptOffer` (`modules/integrations/loadsmartv2/service/loadboard.go:93`) is removed; the conflict branch looks up the load by the shipment UUID from the create payload (`loadboards/service/loads.go:186`, `loadboards/load_builder/load_builder.go:135-136`), not by the carrier user's Alice UUID; after an accepted offer, a build failure answers success-with-note only if the implementation verifies the `shipment:state-changed` consumer creates the load — otherwise that sub-item is reported back as an open question, not shipped as a guess.
14. **NX-8162** (K6): `SqsEventHandler` visibility timeout is longer than the slowest batch or fewer messages are received per call (`cmd/queue_consumer/tasks/sqs_event_handler.go:95-96`, `:44-57`); `ShipmentUpdatedHandler.Handle` logs and continues per shipment instead of returning on the first error (`:247`, `:265-268`), and a foreign-key violation on `load_id` is treated as "load was deleted, skip" at warning (`:487`, `:492`); the carrier-bounced consumer logs the per-load errors from the `DeleteLoads` response (`cmd/queue_consumer/tasks/shipment_carrier_bounced.go:181`, `loads/service/delete_loads/delete_loads.go:108-131`).
15. **NX-8082** (K2): the JWKS fetch stops being a fatal startup dependency for both the BIP and the Highway key fetches (`rest/di.go:700`, `rest/server.go:14`): retry with backoff or fetch lazily on the first token check with background refresh; requests fail, the process does not.
16. **NX-8163** (A1 + F1): `_download_file_object` (`head/accounting/services/submitted_shipment_document.py:131-138`) checks the response status and fails on non-2xx instead of saving the body; `InboundBOLSMSView` (`head/shipments/views.py:543`, `:641-647`) logs a warning with the load and media URL, counts it in a metric, creates no document, and sends no "thank you" text; in loadsmart-fap, `send_entity_to_loop` (`apps/loop/tasks.py:153-182`) stops retrying a Loop 400 on documents while keeping 429 and 5xx retried.
17. **NX-8166** (K8): `getPossibleLatenessTasks` skips the segment when Compass fails and logs a warning with the coordinates (`tasks/service/process_tasks.go:380-391`, `tasks/http/get_tasks.go:64`); the live-loads view logs the same failure at warning (`liveloads/service/service.go:216`, `:249`, `:292`).
18. **NX-8170** (K10): `SetAccountingRequestTimeFrame` (`rest/analytics.go:46-63`) rejects a start date before a sane minimum with 400 (or clamps it — reject is the default unless implementation shows clamping is clearly safer); `rest/analytics.go:133-135` skips `GetProfits` when one of its inputs failed.
19. **NX-8168** (N2): `ShipperInvoiceManager.from_event_payload` (`netsuite_integrator/alice/managers/shipper_invoice.py:11-24`) does not crash the consumer when the shipment is not stored yet: retry later, or store with a nullable shipment and attach later (a migration) — chosen during implementation by how `smartevents` handles a failed event; both are acceptable per the ticket.
20. **NX-8169** (K9): the load payload attached to the `2W0`/`2VJ` events is reduced to IDs (load, organization); driver email, phone number, and tax ID are scrubbed from kamion-server events in the same place as the NX-8087 fix; the `47B` error message keeps no email; the sweep of other issues for the same fields happens with Sentry access at verification time.
21. **NX-8172** (K11): `addMcOrgUow` loads the existing dispatcher and passes their name to the Alice and BIP registrations (`organisations/service/create/service.go:405-407`, `:435-438`, `:489-518`; `modules/integrations/business_identity_platform/service.go:115`); `syncCarrierAliceUUID` still runs after registration; `ErrUnexpectedResponseStatusCode` includes the response body when it has no `detail` field (`modules/integrations/loadsmartv2/client/client.go:126-131`). The "person who already has an Alice account" registration shape follows the Alice owners' answer below; until it arrives, the name passing and the error-body fix are implemented and the Alice payload part keeps its current shape.
22. **NX-8173** (K12): the inverted geofence check becomes `err != nil` (`rest/loads.go:473`); the taken-offers decoder accepts both date formats or skips the single offer (`modules/integrations/loadsmartv2/client/loadboard.go:125`); the facility search drops the `url.QueryUnescape` call (`modules/magazzino/service.go:300`, value from `facilities/http/handlers.go:36`).

## Assumptions

- The fix approach in each Jira ticket is the approved design. The board is pre-triaged by the reporter; implementation verifies the file:line references against code once the repos are provisioned and reports any drift instead of silently diverging.
- Ordering uses the event counts quoted in the tickets, not live Sentry data.
- This spec PR lives in django-jaiminho because it is the only repository this run can push to today. The implementation PRs land in the four ticket repositories; this branch is not reused there.
- File:line references are as written in the tickets in December 2026; branches may have moved since.
- NX-8165's rejected-value error message ships with the hygiene PR (K1) even if the `daily` decision is still open, because it is a log-quality change that unblocks diagnosis.

## Out of scope

- Merging: every PR stays draft until a human decides.
- Jira status changes, comments, and labels: the worker is Jira read-only; proposed mutations go to the foreman.
- Post-deploy verification (each ticket's "no new events after deploy" criterion) and the archived-issue check for `KAMION-SERVER-PRODUCTION-2C9`: for the reporter to run in Sentry after each deploy.
- Data and access work outside the sandbox: the Q4 2026 Indiana row fix (NX-8159), fetching `TR164388` from the Pilot SFTP (NX-8160), the Twilio 20404 root-cause check (NX-8163), the Sentry sweep of other events (NX-8169), the dispatcher DB query (NX-8174), and resending the five December production invoice events (NX-8168).
- The Mid-Continent Packaging NetSuite record decision and data fix (NX-8164) — Finance's call; the code change (N1) is independent of it.

## Open decisions a PR cannot settle (relayed with the approval ask)

1. NX-8165: support `daily` in statement pay (validation and totals) or stop drivers from using it — product decision.
2. NX-8172: how to register a new carrier org for a person who already has an Alice account (no password to send) — Alice owners.
3. NX-8171: whether Kamion should send a late reason when Alice answers 204 — product decision.
4. NX-8169: whether stored Sentry events carrying driver PII need deletion — compliance decision.
5. NX-8164: the NetSuite customer holding the "Mid-Continent Packaging LLC" name — same company (set external id) or different (rename) — Finance.
6. NX-8167: the Peruse 403 reason and API key check — Peruse owners, after the diagnostic logging deploys.
7. NX-8176: whether Alice onboarding should accept DOT-only carriers (the `3E4` message says an MC number is needed) — Alice owners; until answered, the handler tells the user an MC number is needed.
8. NX-8174: whether `47B` blocks the user's login, and the list of dispatchers behind `474`/`476` — needs the DB query above; the ticket's acceptance criteria require both to be written into it.

## Prerequisites

- The four repositories must be provisioned before implementation starts. The factory-config change adding them as deferred repositories is under human review: [factory config review](https://platform.warp.dev/DZEfKZt2J051tZvrWpZ3UJ/review?branch=task%2F1da09f82%2Fadd-sentry-fix-repos). As of December 16 the checkout helper still rejects them (`repository is not in execution deferred preparation`), and the direct GitHub MCP path is denied for kamion-server.
- Per the pre-work discovery: the Factory task search and PR search on the relevant repositories were unavailable (tool errors), recorded as unavailable lookups rather than "no match". NX-7788 (Done, kamion-server #4813) is the delivered prior work NX-8160 builds on; NX-8158 is Waiting for deploy and interacts with NX-8168; NX-8080 overlaps NX-8174's code area — coordinate, do not duplicate.

## Validation criteria

- Per-ticket: the acceptance criteria in each Jira ticket, implemented as named unit tests in the corresponding PR — every ticket row above lists the file the test targets; each PR's tests fail before the change and pass after it.
- Batch-level: all 16 PRs green on CI; each PR description states what changed and how it was verified; no PR is merged by an agent.
- Post-deploy (reporter, per ticket): the listed Sentry issues receive no new events — including `KAMION-SERVER-PRODUCTION-2C9`, which is archived in Sentry and must be checked explicitly.
- Approval criterion for this plan: the requester approves this revision (in writing or on the draft PR).
