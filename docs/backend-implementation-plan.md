# Benchmate Backend Implementation Plan

> **Approval gate:** This revision is for review only. Do not implement application code until the user explicitly approves implementation. After approval, independent foundations may proceed without waiting for unrelated decisions; user-specific persistence and task work remain blocked as described below. No live Supabase connection or migration is authorized.

## Execution principles

- Implement the existing `backend/` in place; do not generate or move either application.
- Treat the candidate API contracts in `docs/backend-spec.md` as the sole contract source. Resolve changes in the specification before changing both clients and server.
- Keep each user-data endpoint behind Supabase Email Auth and a verified identity/ownership boundary. Never ship a permissive or anonymous fallback while the identity/RLS design is unresolved.
- Only serve owner-approved/current content; do not seed the supplied demo records.
- Keep automated database tests isolated from live Supabase. Use PostgreSQL Testcontainers if Docker is available; otherwise use a separate isolated PostgreSQL test DB. Use H2 only with documented PostgreSQL incompatibilities.
- No commits, pushes, live database DDL, real credentials, or destructive SQL are part of this plan.

## Revised execution sequence and dependencies

1. **Now:** Review these documents only; do not modify application code, manifests, or connect to Supabase.
2. **After explicit implementation approval:** Independently perform Increment 1's PostgreSQL/Flyway configuration and isolated tests; prepare generic DTO/error/CORS and Angular configuration scaffolding from Increments 4, 7, and 8 without exposing feature endpoints. Prepare Email Auth/JWT tests against local fixtures and a test JWKS independently of database access. Preserve existing mocks and UI.
3. **Before real Auth integration:** Verify the public JWKS URI, issuer, applicable audience, and rotation behavior; settle the Email Auth confirmation, redirect, session, and sign-in UX. Test token validation independently; do not infer database authorization from a valid token.
4. **Before user-specific schema or persistence:** Define and test subject mapping, an effective non-bypass database role, RLS policies and transaction-safe identity propagation/cleanup with Session Pooler connection reuse. Task schema and endpoints additionally require a source and assignment/ownership decision. Keep these blocked until their own prerequisites are met.
5. **Before content integration:** Define the production content source, approval and public/authenticated read policy. Never seed the existing sample content as production records. Implement only separately approved, verified endpoints, then integrate them feature by feature.
6. **Release:** Preserve local Concierge and feedback, run isolated tests/builds, complete documentation and security review. A live connection or migration requires separate explicit authorization and verified credentials/role; approval of this plan alone does not grant it.

## Gate 0 — Resolve product and security decisions

- **Goal:** Approve an implementable data, identity, content, Concierge, feedback, and deployment scope.
- **Requirements:** REQ-002–REQ-010, REQ-012, REQ-014.
- **Files to create:** None.
- **Files to modify:** `docs/backend-spec.md` (only after the user provides decisions; retain the decision record).
- **Tests to add:** None.
- **Commands:** None.
- **Expected result:** The user has confirmed Email Auth and confirmation enabled, anonymous sign-in disabled, current ES256/P-256 signing, the local Session Pooler URL/username, demo-only sample content, frontend-only deterministic Concierge, and frontend/session-only feedback. Verification endpoint/issuer/audience, auth UX, task source, effective DB role, RLS mapping, content access policy, and deployment remain unresolved.
- **Failure/rollback:** Independent foundations may proceed only after implementation approval. If identity/RLS or task source remains unresolved, do not implement or expose the affected persistence/endpoint and keep demo behavior unchanged. Do not invent records or unauthenticated access.
- **Manual configuration:** Provision the database password locally without sharing it in documents or logs. Verify exact public JWKS URI/issuer/applicable audience and the Session Pooler role/TLS details; obtain approved content only if production content APIs are in scope.

## Increment 1 — Migrate backend dependencies and configuration

- **Goal:** After implementation approval, replace MySQL-only dependencies/properties with environment-driven PostgreSQL and Flyway configuration and isolated tests. This foundation does not depend on resolving the task source or user-specific schema.
- **Requirements:** REQ-013, REQ-014.
- **Files to create:** `backend/.env.example` with placeholders only (including the selected Auth design's issuer/audience variables); isolated test profile/config if needed.
- **Files to modify:** `backend/pom.xml`, `backend/src/main/resources/application.properties`, relevant backend test configuration, root `.gitignore` (correct `.env.example` exception while preserving ignores).
- **Tests to add:** Startup/configuration test proving missing required DB settings fail clearly; no MySQL fallback; ensure ordinary tests do not require live Supabase.
- **Commands:** From `backend/`: `.\mvnw.cmd clean test`.
- **Expected result:** PostgreSQL JDBC dependency replaces MySQL Connector/J; Flyway PostgreSQL support matches selected versions; `spring.datasource.url=${SUPABASE_DB_URL}`, `spring.datasource.username=${SUPABASE_DB_USERNAME}`, and `spring.datasource.password=${SUPABASE_DB_PASSWORD}`; SQL logging is not enabled by default; `ddl-auto=validate` is used for shared environments.
- **Failure/rollback:** If Spring Boot/Flyway compatibility or test isolation fails, revert only these scoped configuration changes and resolve the version/config issue before schema work. Preserve `backend/target/` ignore.
- **Manual configuration:** The supplied local target is `jdbc:postgresql://aws-1-ap-southeast-2.pooler.supabase.com:5432/postgres` with username `postgres.cywmqnmmpfvilhyvhngv`; supply its password only through a local secret manager/environment. A `.env` file is not automatically loaded by Spring Boot: document the actual supported loading method. Do not connect live without separate authorization or assume this user's role enforces RLS.

## Increment 2 — Define and validate the PostgreSQL schema

- **Goal:** Implement only approved tables, constraints, indexes, and RLS preparation using versioned PostgreSQL migrations.
- **Prerequisites:** User-specific schema is blocked by verified identity mapping, RLS/role and pooler propagation; task schema also requires a task source/ownership decision. Content schema requires an approved source/access policy. No migrations are executed in the current planning phase.
- **Requirements:** REQ-002–REQ-007, REQ-013–REQ-014, limited to approved persisted resources.
- **Files to create:** `backend/src/main/resources/db/migration/V1__create_approved_schema.sql` and subsequent ordered migrations only when schema changes require them.
- **Files to modify:** `backend/src/main/resources/application.properties` (`ddl-auto=validate` and Flyway settings if not completed in Increment 1); isolated DB test configuration.
- **Tests to add:** Migration application/validation tests against PostgreSQL Testcontainers or isolated PostgreSQL; check constraints, foreign keys, uniqueness, indexes, and RLS behavior for the selected connection/identity model.
- **Commands:** From `backend/`: `.\mvnw.cmd clean test`; on a migration change, run the focused migration/repository tests first.
- **Expected result:** Schema matches approved DTO/domain decisions and supports fail-closed governance and user isolation. No demo content is inserted.
- **Failure/rollback:** Never execute destructive migration SQL on live Supabase as part of tests. For a live migration, report exact SQL and affected objects, take an approved backup, and provide a safe rollback/forward-fix plan before execution.
- **Manual configuration:** Docker for Testcontainers or a separately provisioned isolated PostgreSQL DB. Live Supabase application remains a separate, explicitly approved deployment operation.

## Increment 3 — Add entities and repositories

- **Goal:** Implement only approved persistence mappings and query boundaries.
- **Prerequisites:** Increment 2's applicable schema and RLS gates; task repositories additionally require an authoritative source. Do not implement a user-specific repository as an unprotected substitute.
- **Requirements:** REQ-002, REQ-003, REQ-005–REQ-007, REQ-014.
- **Files to create:** In `backend/src/main/java/com/benchmate/backend/`: approved `entity/` classes and `repository/` interfaces for the selected records; add `security/` identity boundary after implementation approval and verification configuration.
- **Files to modify:** Migration(s) from Increment 2 if model validation reveals a documented mismatch; repository test fixtures.
- **Tests to add:** Repository tests for list scoping, ownership, approved-content filtering, status uniqueness/constraints, and persisted task/save behavior.
- **Commands:** From `backend/`: `.\mvnw.cmd -Dtest=*RepositoryTest test` (after naming tests) and `.\mvnw.cmd clean test`.
- **Expected result:** JPA entities map to the Flyway schema; client-controlled user IDs are not accepted; sensitive data is scoped at the repository/service boundary and protected by RLS where approved.
- **Failure/rollback:** Do not create a `User` entity or loosen RLS to accommodate a mapping. Return to Gate 0 if identity semantics cannot map safely.
- **Manual configuration:** None beyond the isolated database. Do not use real Supabase data for fixtures.

## Increment 4 — Define DTOs, mapping, validation, and error responses

- **Goal:** Establish typed request/response contracts and safe validation/error behavior before controller/API integration.
- **Requirements:** REQ-002–REQ-007, REQ-011.
- **Files to create:** `backend/src/main/java/com/benchmate/backend/dto/request/`, `dto/response/`, `mapper/`, and `exception/` classes scoped to approved endpoints.
- **Files to modify:** `docs/backend-spec.md` first if any DTO field changes; then matching DTO/model files.
- **Tests to add:** Generic error response shape and, once corresponding scope is approved, Bean Validation tests for task status, response field mapping, and governance projections; ensure no entity is serialized directly. No backend Concierge DTO is in scope.
- **Commands:** From `backend/`: `.\mvnw.cmd -Dtest=*DtoTest,*ExceptionHandlerTest test`; then `.\mvnw.cmd clean test`.
- **Expected result:** Contract examples and serialized DTO field names match the approved spec and existing TypeScript field names; error responses do not leak internals.
- **Failure/rollback:** If frontend-compatible naming conflicts with approved domain meaning, amend and approve the spec before code changes; do not add aliases or success-shaped defaults silently.
- **Manual configuration:** None.

## Increment 5 — Implement service layer and business rules

- **Goal:** Implement transactions and domain rules without HTTP concerns.
- **Requirements:** REQ-002–REQ-007, as approved.
- **Files to create:** `backend/src/main/java/com/benchmate/backend/service/` classes for approved task and content data only. Do not move Concierge behavior to the backend under the current user decision.
- **Files to modify:** Approved repositories/entities/DTO mappers if necessary.
- **Tests to add:** Focused service tests for permitted/disallowed task transitions, failed writes preserving state, governance and contact release filtering, and per-user saved learning.
- **Commands:** From `backend/`: `.\mvnw.cmd -Dtest=*ServiceTest test`; then `.\mvnw.cmd clean test`.
- **Expected result:** Business logic is independently tested and does not rely on Spring controllers or live Supabase.
- **Failure/rollback:** Do not integrate a third-party AI, accept unapproved content, or persist user prompts/feedback. Keep the existing Concierge local and deterministic.
- **Manual configuration:** Approved policy/learning/contact data source and current reviewed records, if that source is part of the accepted scope.

## Increment 6 — Implement Email Auth, JWT validation, and database identity propagation

- **Goal:** Enforce the approved authentication, current-user mapping, endpoint access, and PostgreSQL RLS model.
- **Requirements:** REQ-005, REQ-012, REQ-014.
- **Prerequisites:** Local fixture/JWKS tests may be prepared independently after implementation approval. Production JWT verification needs the exact verified public JWKS URI, issuer and applicable audience; user-specific persistence also requires the separately resolved RLS/identity model. Auth UX and confirmation/redirect details must be settled before the real frontend flow.
- **Files to create:** `backend/src/main/java/com/benchmate/backend/security/` configuration/principal mapping and security tests; issuer/audience settings and a JWKS setting only if the verified configuration requires it.
- **Files to modify:** `backend/pom.xml` for Spring Security/resource-server dependencies after implementation approval; `application.properties`; RLS migrations and repository boundaries only after their prerequisites are met.
- **Tests to add:** Missing/invalid-signature/expired/wrong-issuer/wrong-applicable-audience tokens, `401`/`403`, ES256 verification with a local test JWKS, key rotation without a hardcoded key ID, and unknown/unavailable keys failing closed. Once RLS is designed, test cross-user isolation, transaction cleanup, and reused pooled connections with the approved non-bypass role.
- **Commands:** From `backend/`: `.\mvnw.cmd -Dtest=*SecurityTest test`; then `.\mvnw.cmd clean test`.
- **Expected result:** Supabase Email Auth provides an access token; Spring Security validates signature, expiration, issuer and applicable audience using the verified public JWKS, including safe rotation. No individual public key or key ID is hardcoded. Only validated identity is trusted; DB access never bypasses RLS.
- **Failure/rollback:** If issuer/audience, JWK validation, or RLS claim propagation cannot be verified, do not expose personal endpoints. Keep them unavailable rather than disabling authentication.
- **Manual configuration:** Confirmed public JWKS URI/issuer/applicable audience, Email Auth session UX, and database role/policies. Never use a legacy JWT shared secret, private signing key, secret API key, or service-role key.

## Increment 7 — Expose REST controllers and CORS

- **Goal:** Publish only approved endpoints after services, DTOs, validation, and security tests pass.
- **Prerequisites:** Generic CORS/error configuration can be tested independently after approval, but feature endpoints must wait for their own data, access, identity, and RLS prerequisites.
- **Requirements:** REQ-002–REQ-007, REQ-011–REQ-014.
- **Files to create:** `backend/src/main/java/com/benchmate/backend/controller/` controllers and `config/` CORS configuration.
- **Files to modify:** `backend/src/main/resources/application.properties` for `FRONTEND_ORIGIN`; error handler/DTOs only if spec-aligned.
- **Tests to add:** Spring MVC tests for each approved method/path, request validation, success/error statuses and JSON shape, CORS allow/deny origins, and protected endpoint access.
- **Commands:** From `backend/`: `.\mvnw.cmd -Dtest=*ControllerTest test`; then `.\mvnw.cmd clean test`.
- **Expected result:** Routes match Section 5 exactly; no generic CRUD or administrative endpoints appear; CORS permits only configured origin/methods/headers.
- **Failure/rollback:** Disable only the failing endpoint/configuration; do not loosen CORS or security to make tests pass. Do not deploy until the complete endpoint contract is verified.
- **Manual configuration:** Set the approved frontend origin for each environment.

## Increment 8 — Configure Angular API access and integrate verified endpoints

- **Goal:** Add one configurable API base URL and typed HttpClient integration, replacing mocks only after matching endpoints pass backend tests.
- **Prerequisites:** API configuration can be prepared independently after approval. Real Email Auth requires the approved UX/configuration; feature integration requires verified corresponding endpoints and user-specific persistence gates.
- **Requirements:** REQ-002–REQ-007, REQ-011–REQ-012 as approved.
- **Files to create:** Angular environment config under `frontend/src/environments/`; typed API request/response interfaces and only necessary feature service tests.
- **Files to modify:** `frontend/angular.json` (configure and verify `fileReplacements`), `frontend/src/app/app.config.ts` (HttpClient provider), only affected service/model/component files. Do not alter unrelated routes, styling, or accessibility.
- **Tests to add:** HttpClient testing for API paths/payloads, error mapping, task status rollback, and saved state handling. Add the Supabase Auth session/token integration and interceptor only after the sign-in/session UX and supported Angular integration are approved. Preserve existing component behavior tests.
- **Commands:** From `frontend/`: `npm test -- --watch=false`; `npm run build`.
- **Expected result:** One API base URL drives requests; TypeScript DTO names match the documented backend JSON; loading, empty, validation, retry, and accessibility behavior remains clear. The Concierge stays frontend-only. No database or privileged secrets enter Angular; the Auth publishable key is public.
- **Failure/rollback:** Integrate one verified feature at a time. If an endpoint is unavailable or unverified, retain its existing mock service rather than making it silently fail or partially mixing mock/real results.
- **Manual configuration:** Set local `API_BASE_URL` to `http://localhost:8080/api/v1`; configure `SUPABASE_URL` as `https://cywmqnmmpfvilhyvhngv.supabase.co` and provide `SUPABASE_PUBLISHABLE_KEY` via the approved local/build configuration. Do not hardcode the actual key in tracked source. The key is public and visible in the browser, not a database credential.

## Increment 9 — Preserve frontend-only Concierge and feedback

- **Goal:** Keep the existing deterministic Concierge and session-only feedback unchanged.
- **Requirements:** REQ-008–REQ-010.
- **Files to create:** None.
- **Files to modify:** None, unless unrelated verified API integration requires updating its tests without changing behavior.
- **Tests to add:** None; preserve and run existing Concierge and feedback tests as part of the frontend suite.
- **Commands:** From `frontend/`: `npm test -- --watch=false`.
- **Expected result:** No Concierge endpoint, AI provider, feedback endpoint, feedback table, question logging, or persistence is introduced.
- **Failure/rollback:** If an API integration changes these behaviors accidentally, revert the Concierge/feedback integration and keep the existing frontend implementation.
- **Manual configuration:** None. A future change requires separately approved scope and privacy review.

## Increment 10 — Documentation, full verification, and final Git/security review

- **Goal:** Document the implemented and actually verified system; perform final checks without staging or committing.
- **Requirements:** REQ-001–REQ-014, only those implemented and approved or explicitly retained as frontend-only.
- **Files to create:** Final `.env.example` additions only if not already done; update operational docs as needed.
- **Files to modify:** Root `README.md`; `docs/backend-spec.md` and this plan to mark implemented/deferred decisions; `.gitignore` only for confirmed ignore corrections.
- **Tests to add:** None beyond requirement-driven tests above.
- **Commands:** From `backend/`: `.\mvnw.cmd clean test` and `.\mvnw.cmd clean package`. From `frontend/`: `npm test -- --watch=false` and `npm run build`. From repository root: `git status --short --untracked-files=all`, `git --no-pager diff`, `git check-ignore backend/target/ frontend/node_modules/`.
- **Expected result:** Report only commands actually run and passed; confirm MySQL references/dependencies removed, PostgreSQL environment placeholders used, endpoint/model parity, safe CORS/RLS, no credentials, no generated outputs staged, frontend layout intact, no nested `.git`, and backend remains directly under root.
- **Failure/rollback:** Fix scoped regressions before release; do not rewrite history, stage, commit, push, delete files, or run live destructive SQL. If a security check fails, stop release and report the blocker.
- **Manual configuration:** Provision actual secrets through the approved local/hosting secret manager. A live connection or migration requires separate explicit authorization; before any destructive migration report exact SQL and affected objects and obtain an approved backup/rollback plan.

## Requirement mapping

| Requirement ID | Plan increments | Evidence when approved implementation is complete |
|---|---|---|
| REQ-001 | 8, 10 | Existing routes preserved; existing app tests/build pass. |
| REQ-002 | 2–5, 7–8, 10 | Task schema/repository/service/controller tests; dashboard/task API integration tests. |
| REQ-003 | 2–5, 7–8, 10 | Transition and failure tests; frontend rollback/retry tests. |
| REQ-004 | 2–5, 7–8, 10 | Approved-content service/controller tests; frontend recommendation mapping tests. |
| REQ-005 | 0, 2–8, 10 | Approved identity and join schema; RLS/isolation/idempotency and frontend save tests. |
| REQ-006 | 0, 2–5, 7–8, 10 | Governance service/controller tests and policy frontend tests. |
| REQ-007 | 0, 2–5, 7–8, 10 | Contact release/email/RLS tests and frontend contact mapping tests. |
| REQ-008 | 0, 9, 10 | Existing frontend-only deterministic Concierge behavior and current local service tests; no backend endpoint. |
| REQ-009 | 0, 9, 10 | Existing frontend-only fallback/privacy behavior and current local service tests; no backend endpoint. |
| REQ-010 | 0, 9–10 | Existing local-only feedback tests; persistent tests only if privacy-approved. |
| REQ-011 | 4, 7–10 | Error response/controller tests and feature loading/retry tests. |
| REQ-012 | 0, 6–10 | Security configuration, token validation, ownership/RLS isolation tests; otherwise protected endpoints remain unavailable. |
| REQ-013 | 1–2, 10 | Missing-env startup test; MySQL dependency/config scan; isolated PostgreSQL tests. |
| REQ-014 | 1–7, 10 | Ordered Flyway migrations, Hibernate validation, constraints, and actual RLS integration tests. |

## Current gate status

- Repository discovery is complete to the evidence listed in `docs/backend-spec.md`.
- The specification and this plan are prepared for review.
- The worktree had an already-untracked `backend/` starter before these documents; it was not modified.
- No application code or credentials were changed, and no Supabase connection, migration, test, or build was run as part of this approval-gate task.
- **Resolved by user:** Supabase Email Auth with confirmation enabled and anonymous sign-in disabled; current ES256/P-256 signing key; local Session Pooler URL and username; demo-only sample content; frontend-only deterministic Concierge; frontend/session-only feedback. Social providers, backend Concierge, and backend feedback are out of MVP scope.
- **Remaining blockers:** Exact public JWKS URI, issuer, applicable audience and sign-in/session UX; task source/ownership; identity-to-database mapping, effective role and RLS propagation; locally provisioned password and verified Session Pooler connection/TLS; production content/access policy if content endpoints are enabled; deployment origin.
- **Next action:** obtain explicit implementation approval. Only independent foundations may then proceed; all user-specific persistence remains blocked until its RLS/identity prerequisites are resolved, and task functionality also waits for its source. Live Supabase access requires separate explicit authorization.
