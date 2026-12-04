# Benchmate Backend Specification

## 1. Purpose and scope

This specification records the behaviors visible in the existing Angular MVP and the candidate Spring Boot API needed to replace its local mock services. It is an approval-gate document, not implementation authorization.

The existing app currently provides a demo workspace: tasks and saved-learning state live in Angular memory, the Concierge uses deterministic local intent matching, and policies, learning recommendations, and contacts are sample content. There is no live API, authenticated user, administrative content-management workflow, or production-approved content source. The backend should eventually serve only approved content and persist only data for which an identity, ownership, retention, and privacy decision has been approved.

The recommended transport and database pattern is Angular → Spring Boot REST → Supabase PostgreSQL over JDBC (Option A), with Supabase Auth for user-specific data (the user's approval-gate decision). Neither Supabase Auth nor API integration exists in the current repository. No live Supabase connection or migration is authorized or verified by this document.

This revision returns to the approval gate: **no application implementation is authorized yet**. After explicit approval, independent foundations can proceed as described in Section 13, but proposed endpoints and data structures remain candidates. User-specific persistence must wait for the identity/RLS design; task functionality also requires an authoritative task source.

## 2. Repository assessment

### Frontend

- Standalone Angular application in `frontend/`; routes are declared in `frontend/src/app/app.routes.ts`, and providers in `frontend/src/app/app.config.ts`.
- `frontend/package.json` and `frontend/package-lock.json` declare Angular `^22.3.0`, TypeScript `~6.0.2`, RxJS `~7.8.0`, Vitest `^5.0.0`, and npm `11.17.0`. Angular is not to be upgraded for this work.
- The app uses signals and RxJS with injectable feature services. There is no `HttpClient`, `fetch`, authentication provider, guard, interceptor, environment configuration, `localStorage`, or `sessionStorage`.
- Routes: `/dashboard`, `/tasks`, `/learning`, `/policies`, `/contacts`, `/concierge`; `/profile` and `/settings` are placeholders. Unknown routes redirect to `/dashboard`.
- Existing tests use Angular's unit-test builder and Vitest. `package.json` defines `npm run build` and `npm test`; there is no lint script.
- `frontend/docs/` documents accessibility, content governance, and feedback limits. Those constraints are part of this contract.

### Backend

- The existing, untracked `backend/` project is directly under the repository root; it is not a nested Git repository. It must be modified in place.
- `backend/pom.xml` declares Spring Boot `4.2.0`, Java `21`, Maven, JPA, Bean Validation, Spring MVC, Lombok, DevTools, MySQL Connector/J, and Spring Boot JPA/validation/MVC test starters.
- `backend/src/main/java/com/benchmate/backend/BackendApplication.java` is the only application class. There are no entities, repositories, services, controllers, migrations, security configuration, or API tests.
- `backend/src/main/resources/application.properties` sets a local MySQL JDBC URL, `${DB_USERNAME}`, `${DB_PASSWORD}`, Hibernate `ddl-auto=update`, and SQL logging.
- `backend/src/test/java/com/benchmate/backend/BackendApplicationTests.java` contains only a Spring context-load test. It currently depends on application configuration/database availability and does not test an API or business behavior.
- `backend/.gitignore` ignores `target/`. The root `.gitignore` ignores `.env` and `.env.*`, but its exception is misspelled as `!.env.examplen`; placeholder example files may therefore need an explicit ignore-rule correction. Existing generated `backend/target/` is local and ignored.

### Existing data and authentication evidence

- All data providers are local arrays or in-memory signals; all mock request delays/failures are frontend simulations.
- A front-end `DEMO_USER` appears in the header and greeting. The account menu's logout action explicitly says no authentication is configured.
- The Concierge service test that prevents disclosure of another employee's task information is a test of the local demo's intent rules; it does not establish an identity provider, token contract, authorization boundary, or server-side ownership model.
- There are no PostgreSQL connection properties, Supabase SDK references, JWT settings, or Supabase Auth flow in the repository. The user subsequently supplied local Session Pooler connection details and Auth configuration; those statements have not been independently verified by connecting to Supabase.

## 3. Confirmed product behavior

Only repository-backed behavior is treated as confirmed:

1. The dashboard loads its module list plus task and learning state, reports required-task progress, shows up to two upcoming required tasks, and offers retry on load failure. The module list is static UI navigation, not a separately managed resource. Evidence: `frontend/src/app/features/dashboard/dashboard.component.ts`, `dashboard.service.ts`, and `dashboard.component.html`.
2. The task page displays required and development tasks. Users may complete or reverse only the status transitions permitted by each task's `canComplete`/`canReverse` flags. Progress counts required tasks only; failed writes preserve the old state and offer retry. Task state resets on full reload. Evidence: `frontend/src/app/features/tasks/task.models.ts`, `task.service.ts`, `tasks.component.ts`, and `tasks.component.html`.
3. Learning shows recommendations with search, skill and level filters, and a saved-only view. A recommendation can be saved or unsaved; failed changes preserve the prior state. Both recommendations and saved IDs are in-memory demo state and reset on reload. Only approved/current content appears in production; Concierge grounding further requires explicit grounding approval. Evidence: `frontend/src/app/features/learning/learning.models.ts`, `learning.service.ts`, `frontend/src/app/features/dashboard/learning-card.component.ts`, and `frontend/src/app/core/content-governance.ts`.
4. Policies & FAQs support search, category filtering, query-parameter category selection, visible result counts, and retry. The supplied records are explicitly demo content and are not production- or grounding-approved. Evidence: `frontend/src/app/features/policies/policy.models.ts`, `policy.service.ts`, `policies.component.ts`, and `frontend/docs/content-governance.md`.
5. Key Contacts support search, concern-category filtering, alternate support routes, and retry. A production contact must pass shared content eligibility and contact-specific owner-review, release-approval, and reviewed-status checks; only an approved, valid email is shown. Current records are sample data and are not approved for production. Evidence: `frontend/src/app/features/contacts/contact.models.ts`, `contacts.service.ts`, `contacts.component.ts`, and `frontend/docs/content-governance.md`.
6. The Concierge accepts a trimmed question up to the input's native 1,000-character limit, provides suggested prompts, and locally matches a small set of deterministic intents against the current task data or eligible content. Unsupported or unsafe requests get an evidence-free fallback. Question and conversation state are not persisted or logged. It is explicitly not a live AI. Evidence: `frontend/src/app/features/concierge/concierge.component.html`, `concierge.component.ts`, `concierge.service.ts`, and `README.md`.
7. Feedback is an optional rating with optional text up to 500 characters. It is held in memory per response, updated in place, not sent externally, and not logged. The UI warns against personal, confidential, or sensitive text. A backend persistence/retention design requires privacy review. Evidence: `frontend/src/app/features/concierge/feedback.models.ts`, `feedback.service.ts`, `feedback.component.html`, and `frontend/docs/feedback.md`.
8. Profile and Settings are placeholders. Authentication, logout, and account management are not implemented. Evidence: `frontend/src/app/features/placeholder/placeholder.component.ts`, `frontend/src/app/app.ts`, and `README.md`.

The frontend does not contain real organization task assignments, owner-approved policies, released contacts, or production learning metadata. Demo records and simulated review flags are not acceptable production seed data.

## 4. Frontend workflows

| Workflow | Route / component | User action and input | Existing validation | Success | Errors / data | Evidence |
|---|---|---|---|---|---|---|
| Dashboard | `/dashboard`; `DashboardComponent` | Open dashboard; no editable input. | None. | Module links, task progress, upcoming required tasks, and up to three learning cards render. | Loading and retryable generic error. Requires dashboard module config, task list, and learning recommendations. | `frontend/src/app/features/dashboard/dashboard.component.ts`, `dashboard.component.html`, `dashboard.service.ts` |
| Tasks | `/tasks`; `TasksComponent` | View tasks; toggle a task between `todo` and `completed`. | Service rejects unknown IDs, unchanged status, or transitions disallowed by task flags. Only required tasks affect progress. | Task state updates and an accessible announcement reports the new status/progress. | Initial load and save errors; failed save preserves old state. Requires task fields in `task.models.ts`. | `frontend/src/app/features/tasks/tasks.component.ts`, `tasks.component.html`, `task.service.ts` |
| Learning | `/learning`; `LearningComponent`, `LearningCardComponent` | Search title/category/provider; filter skill and level; toggle saved-only; save/unsave. | Save rejects unavailable IDs and duplicate pending changes. Content-governance eligibility filters production-visible data. | Filtered cards and saved count update; success is announced. | Retryable load error; save error preserves state. Search is client-side, unbounded, and case-insensitive. | `frontend/src/app/features/learning/learning.component.ts`, `learning.component.html`, `frontend/src/app/features/dashboard/learning-card.component.ts` |
| Policies & FAQs | `/policies`; `PoliciesComponent` | Search title/body/category/keywords; choose category; query parameter may preset category. | Only configured categories are selected; shared production eligibility applies outside dev reviewer mode. | Matching approved items and result count render. | Retryable load error; empty/category-empty states have reset and support links. | `frontend/src/app/features/policies/policies.component.ts`, `policies.component.html`, `policy.service.ts` |
| Key Contacts | `/contacts`; `ContactsComponent` | Search name/responsibility/concern/category; choose concern category; follow approved email or alternate route. | Category must be one of the model's values; release eligibility and email format/approval are checked. | Matching released contact cards render. | Retryable load error; empty states link to existing support paths. | `frontend/src/app/features/contacts/contacts.component.ts`, `contacts.component.html`, `contacts.service.ts` |
| Concierge | `/concierge`; `ConciergeComponent` | Submit free text or one of four prompts. | Trimmed blank questions are ignored; duplicate submission is blocked while pending; HTML limits input to 1,000 chars. Local intent logic avoids unsupported/other-person data. | Deterministic response, sources/actions, or explicit fallback. | Retryable technical error. User text and chat remain in component memory only. | `frontend/src/app/features/concierge/concierge.component.ts`, `concierge.component.html`, `concierge.service.ts` |
| Feedback | Embedded under a completed Concierge answer; `FeedbackComponent` | Choose helpful/not helpful; optionally enter a comment. | Rating is a two-value enum; comment is bounded to 500 chars; duplicate pending submission is rejected. | One in-memory record per response; updates replace that record. | Retryable error; input remains available. No telemetry or backend persistence. | `frontend/src/app/features/concierge/feedback.component.ts`, `feedback.component.html`, `feedback.service.ts` |
| Account placeholders | `/profile`, `/settings`; `PlaceholderComponent` | Open account menu links. | None. | Placeholder message only. | Logout displays an explanatory demo notice; no auth request occurs. | `frontend/src/app/app.ts`, `frontend/src/app/app.html`, `frontend/src/app/features/placeholder/placeholder.component.ts` |

No Reactive Forms, explicit Angular form validators, storage APIs, API URLs, HTTP calls, or create/update/delete administration workflows were found. Existing native `maxlength` attributes are not a substitute for server-side validation.

## 5. API contract

The following is a **candidate contract for review**, not authorization to implement. It preserves current field names where possible. Dashboard module configuration stays frontend-owned. No generic CRUD or feedback-persistence endpoint is proposed.

### Common contract

- Base path: `/api/v1`. JSON requests use `Content-Type: application/json`; responses use `application/json`.
- All paths and DTOs below require agreement on identity and access policy before release. If a candidate resource is user-specific, it must be protected and scoped to the validated current user; it must never accept a caller-supplied user ID.
- Supabase Email Auth is required for user-specific data. User-specific endpoints must use `Authorization: Bearer <access-token>`; Spring Boot must validate it before deriving identity. These endpoints remain unavailable until JWT configuration, identity mapping, and RLS propagation are verified. Public versus authenticated access for approved organizational content remains undecided; do not make that access permissive by default.
- Use ISO-8601 UTC timestamps where timestamps are returned. Do not include Hibernate entities in responses.
- Request validation errors return `400`; missing resources `404`; invalid state transitions/conflicts `409`; unauthenticated and unauthorized requests `401`/`403`; unexpected server failures `500`. No stack trace or database error is returned.
- Repository evidence supports candidate DTO fields, not source-of-truth, write ownership, or a production database population process.

### Candidate endpoint catalogue

#### API-001 — Read tasks

- **Requirement:** REQ-002; **method/path:** `GET /api/v1/tasks`
- **Purpose:** Supply the current task list to Dashboard, Tasks, and the task-grounded Concierge intent.
- **Auth/ownership:** Supabase Auth is required if these are user-specific task records; return only records scoped to the validated identity. The task source and identity-to-database mapping remain unresolved, so do not serve real task records until settled.
- **Headers/parameters:** `Authorization: Bearer <access-token>` for user-specific tasks; no path or query parameters.
- **Request:** None.
- **Validation:** Server returns only tasks visible to the authenticated user; do not trust a client user identifier.
- **Response DTO/example:** `Task[]`, e.g. `[{"id":"onboarding","title":"Complete bench onboarding","description":"Get familiar with your bench journey.","category":"required","status":"todo","canComplete":true,"canReverse":true,"dueDate":null,"supportingLink":null}]`.
- **Success:** `200 OK`. **Errors:** `401`, `403`, `500`.
- **Consumer/evidence:** `TaskService.load()`, `DashboardComponent`, `TasksComponent`, `ConciergeService.respond()`; evidence listed in Sections 3–4.

#### API-002 — Change a task status

- **Requirement:** REQ-003; **method/path:** `PATCH /api/v1/tasks/{taskId}/status`
- **Purpose:** Complete or reverse one existing task status.
- **Auth/ownership:** Must be authenticated and scoped to the current user's task after the identity decision. `taskId` is the existing stable string ID.
- **Headers/parameters:** `Content-Type: application/json`; `Authorization: Bearer <validated-access-token>`; path parameter `taskId`.
- **Request DTO/example:** `{"status":"completed"}`. Allowed values: `todo`, `completed`.
- **Validation:** Reject null/unknown status; derive `canComplete`/`canReverse` from trusted task data and enforce transitions server-side. Do not accept client-supplied flags, task fields, or user ID.
- **Response DTO/example:** Updated `Task`, same shape as API-001.
- **Success:** `200 OK`. **Errors:** `400` invalid body, `401`, `403`, `404` unknown/not-owned task, `409` disallowed/current-state transition, `500`.
- **Consumer/evidence:** `TaskService.saveStatus(id, status)` and `TasksComponent.updateTask()`.

#### API-003 — Read production-eligible learning

- **Requirement:** REQ-004; **method/path:** `GET /api/v1/learning/recommendations`
- **Purpose:** Supply recommendation records used by Learning, Dashboard cards, and eligible Concierge grounding.
- **Auth/ownership:** Public versus authenticated access is not evidenced; decide before release. Only approved/current records may be returned in production.
- **Headers/parameters:** Optional agreed bearer token; no required query parameters (current search/filtering is in the client).
- **Request:** None.
- **Validation:** Server enforces metadata completeness, production approval, and expiry; Concierge grounding also requires explicit grounding approval. Do not use frontend filtering as a security boundary.
- **Response DTO/example:** `LearningRecommendation[]`, e.g. `[{"id":"ai","category":"Generative AI","provider":"Microsoft Learn","title":"Generative AI fundamentals","level":"Beginner","duration":"2 hours","image":"https://example.invalid/course.png","url":null,"variant":"ai","icon":"sparkles","owner":"<approved owner>","source":"<approved source>","contentStatus":"approved","lastReviewed":"2026-01-15","reviewDueDate":null,"approvedForProduction":true,"approvedForGrounding":false}]`.
- **Success:** `200 OK` (empty array is valid when no approved content exists). **Errors:** `401`, `403`, `500`.
- **Consumer/evidence:** `LearningService.load()`, dashboard, learning cards, and `LearningService.getGroundingEligibleRecommendations()`.

#### API-004 — Save a learning item

- **Requirement:** REQ-005; **method/path:** `PUT /api/v1/me/saved-learning/{recommendationId}`
- **Purpose:** Save one currently available recommendation for the current user.
- **Auth/ownership:** Supabase Auth is selected for user-specific data; this endpoint requires validated identity and current-user scoping. Exact token configuration and identity mapping remain unresolved, so it cannot be implemented yet.
- **Headers/parameters:** `Content-Type: application/json`; bearer token; path parameter is a stable recommendation ID.
- **Request:** None.
- **Validation:** Recommendation must exist and be production-visible. Upsert must be idempotent.
- **Response DTO/example:** `{"recommendationId":"ai","saved":true}`.
- **Success:** `200 OK` (idempotent). **Errors:** `401`, `403`, `404`, `409` if a documented state conflict is chosen, `500`.
- **Consumer/evidence:** `LearningService.setSaved(id, true)` via `LearningCardComponent.toggleSaved()`.

#### API-005 — Remove a saved learning item

- **Requirement:** REQ-005; **method/path:** `DELETE /api/v1/me/saved-learning/{recommendationId}`
- **Purpose:** Remove one saved item for the current user.
- **Auth/ownership:** Supabase Email Auth and current-user scoping are required; the subject mapping and RLS propagation remain unresolved.
- **Headers/parameters:** Bearer token; path parameter is a stable recommendation ID.
- **Request:** None.
- **Validation:** Must not remove another user's save. Define whether a nonexistent save is treated idempotently; recommended behavior is idempotent.
- **Response DTO/example:** No body.
- **Success:** `204 No Content`. **Errors:** `401`, `403`, `500`; an unknown recommendation may be treated as idempotent delete if approved.
- **Consumer/evidence:** `LearningService.setSaved(id, false)` via `LearningCardComponent.toggleSaved()`.

#### API-006 — Read policies and FAQs

- **Requirement:** REQ-006; **method/path:** `GET /api/v1/policies`
- **Purpose:** Supply approved policy/FAQ records. Existing category/search filters remain client-side unless separately approved.
- **Auth/ownership:** Public versus authenticated access is unresolved. Return only production-eligible content; sample records are not production-approved.
- **Headers/parameters:** Optional agreed bearer token; no required query parameters.
- **Request:** None.
- **Validation:** Server-side governance and expiry checks fail closed.
- **Response DTO/example:** `PolicyItem[]`, e.g. `[{"id":"first-steps","category":"Getting Started","title":"<approved title>","body":"<approved body>","owner":"<approved owner>","source":"<approved source>","contentStatus":"approved","lastReviewed":"2026-01-15","reviewDueDate":null,"approvedForProduction":true,"approvedForGrounding":false,"isDemo":false,"searchKeywords":[]}]`.
- **Success:** `200 OK` (empty list is valid). **Errors:** `401`, `403`, `500`.
- **Consumer/evidence:** `PolicyService.load()` and `PolicyService.getApprovedGroundingContent()`.

#### API-007 — Read released contacts

- **Requirement:** REQ-007; **method/path:** `GET /api/v1/contacts`
- **Purpose:** Supply contact cards safe for the released directory and eligible Concierge grounding.
- **Auth/ownership:** Public versus authenticated access is unresolved. Return only production-eligible contacts that are owner-reviewed and release-approved.
- **Headers/parameters:** Optional agreed bearer token; no required query parameters.
- **Request:** None.
- **Validation:** Enforce shared governance plus `reviewedByOwner`, `releaseApproved`, reviewed status, and approved, well-formed email. Never trust a client release flag.
- **Response DTO/example:** `ReleasedContact[]`, e.g. `[{"id":"bench","displayName":"Bench Support","initials":"BS","type":"team","responsibility":"<approved responsibility>","supportedConcern":"<approved concern>","concernCategory":"Bench Support","email":null,"alternateSupportRoute":{"label":"View support options","route":"/policies","queryParams":{"category":"Required Actions"}},"isDemo":false,"releaseEligible":true,"owner":"<approved owner>","source":"<approved source>","contentStatus":"approved","lastReviewed":"2026-01-15","approvedForProduction":true,"approvedForGrounding":false}]`.
- **Success:** `200 OK` (empty list is valid). **Errors:** `401`, `403`, `500`.
- **Consumer/evidence:** `ContactsService.getVisibleContacts()`, `getGroundingContactsByCategory()`, and `ContactsComponent`.

### Explicitly not proposed

- No dashboard-module endpoint: its module list is static navigation configuration.
- No Concierge endpoint: the user selected keeping the existing deterministic Concierge as a frontend demo. REQ-008 and REQ-009 remain local-only; no question or chat integration is in scope.
- No feedback endpoint yet: current feedback is intentionally transient and unlogged. Persistence requires approved privacy, retention, identity, response-ID, and reporting requirements.
- No task/recommendation/policy/contact create, delete, or admin-update endpoints: no such UI/workflow or authoritative source is present.
- No profile/settings/authentication endpoints: the routes are placeholders.

## 6. Domain model

These are **candidate storage representations** derived from existing TypeScript types, not approved entities. Use stable string IDs from the current models unless an approved source supplies another identity scheme. UUIDs are not justified for the existing stable content IDs. No production table should be created or seeded until blockers are resolved.

| Candidate | Fields and PostgreSQL mapping | Constraints / relationships / indexes | Ownership, timestamps, deletion |
|---|---|---|---|
| `Task` | `id varchar(64)` PK; candidate `owner_subject text`; `title text`; `description text`; `category varchar(20)` (`required`,`development`); `status varchar(20)` (`todo`,`completed`); `can_complete boolean`; `can_reverse boolean`; `due_date date NULL`; `supporting_link jsonb NULL` containing existing `label`, `url`, `external`. | Non-null ID/title/description/category/status/permission flags and owner subject for personal records; category/status check constraints. Index `(owner_subject, category, status)` only after the actual access pattern is approved. A foreign key to the Supabase identity table depends on confirming subject type/mapping. | Supabase Auth is selected for user-specific data, but task source and owner-subject mapping remain open. Enforce RLS/ownership using validated identity. No creation/update timestamps or deletion behavior is evidenced. |
| `LearningRecommendation` | `id varchar(64)` PK; `category`, `provider`, `title`, `level`, `duration`, `image`, `variant`, `icon` as text/varchar; `url text NULL`; governance metadata: `owner`, `source`, `content_status`, `last_reviewed date`, `review_due_date date NULL`, `approved_for_production boolean`, `approved_for_grounding boolean`. | Required visible fields and governance checks should follow the fail-closed rules in `frontend/src/app/core/content-governance.ts`; `variant` is one of `ai`,`angular`,`azure`,`typescript`. Index only approved category/filter/query patterns after design. | Organization-managed reference content; no owner-management workflow or authoritative source exists. No create/update/delete behavior or timestamps is confirmed. Retain expired/unapproved records for governance traceability; do not serve them in production. |
| `SavedLearning` | Candidate join: `owner_subject text`, `recommendation_id varchar(64)`, `created_at timestamptz`; composite PK `(owner_subject,recommendation_id)`. | FK to `LearningRecommendation`; unique pair; index by `owner_subject`. An identity FK depends on confirming the subject type and accessible identity table. | Requires validated Supabase Auth identity and RLS/ownership. Delete only the current user's association; recommendation deletion/archival is unresolved. Timestamp is a candidate for save history, not present in the UI contract. |
| `PolicyContent` | `id varchar(64)` PK; `category varchar(40)`; `title text`; `body text`; `search_keywords text[] NULL`; governance fields as above; `is_demo boolean`. | Required ID/category/title/body; enforce supported categories and governance checks. Search index strategy is not justified by current small client-side demo. | Organization-managed reference content; current examples are demo-only and no administrative source exists. No CRUD/retention policy for real content is confirmed. |
| `ContactDirectoryEntry` | `id varchar(64)` PK; `display_name text`; `initials varchar(8)`; `type varchar(10)` (`person`,`team`); `responsibility text`; `supported_concern text`; `concern_category varchar(40)`; `email text NULL`; alternate route fields (`label`, `route`, `query_params jsonb`); `review_status varchar(20)`; `reviewed_by_owner boolean`; `release_approved boolean`; governance fields. | Require contact fields; constrain category/type/status; email must be exposed only if owner-approved and valid; production release requires all contact-specific and shared content gates. | Contact ownership/source and a production steward are missing. Never expose sample names as real directory entries. No create/update/delete process or retention is confirmed. |

`TaskStatus` and `ContentStatus` are value types/enums rather than separate tables. Do not add a `User` entity: user profiles and roles are not evidenced; Supabase Auth owns identity if user-specific APIs are implemented. The exact stable subject-to-database key mapping remains unresolved. Concierge interactions and feedback are not candidate persisted entities under the currently documented privacy behavior.

For any eventual shared schema: use Flyway migrations, PostgreSQL-compatible constraints, and Hibernate `ddl-auto=validate`; do not use `ddl-auto=update`. Production data ownership, audit timestamps, archival, and cascade behavior remain undecided.

## 7. Supabase integration decision

**Chosen pattern: Angular → Supabase Email Auth → session/access token → Spring Boot → Supabase PostgreSQL via JDBC.** Angular sends the access token as a bearer token; Spring Security validates it and derives identity before protected operations. The exact JWT verification endpoints and database identity/RLS mapping remain blockers. The supplied `https://cywmqnmmpfvilhyvhngv.supabase.co` is an HTTP project URL, not a JDBC URL. The publishable key is not a database credential.

Browser code may hold only the publishable key (when required for Supabase Auth) and the user's access token. Spring Boot validates tokens. No service-role key, secret key, database password, or signing secret may reach Angular.

**RLS condition:** Spring JDBC access must not silently bypass intended Supabase RLS. Before any user-specific persistence, establish a non-bypass effective role and a verified, transaction-safe way to propagate validated identity to PostgreSQL policies. The supplied Session Pooler username's effective privileges have not been verified and must not be assumed RLS-safe; do not use privileged credentials to bypass RLS. A JDBC connection does not automatically receive the browser user's `auth.uid()` context. Test user isolation and pooled-connection reuse with the exact selected connection mode and role.

The user supplied the Session Pooler host, port, database, and username for local development. They are configuration inputs, not evidence that a connection, role, RLS policy, or deployment has been verified. Database passwords stay in local secret configuration.

## 8. Authentication and authorization

- **Decision:** Supabase Email Auth is required for user-specific functionality. The user confirms Email provider and email confirmation are enabled, anonymous sign-in is disabled, and Azure/Microsoft and other social providers are outside the MVP. These are supplied configuration facts, not independently verified findings.
- **Sign-in/sign-out:** An authenticated Supabase session supplies the bearer access token. Confirmation-enabled email authentication is required; anonymous access must not be used as a fallback. Exact login/registration method and UX, confirmation/redirect handling, recovery, session refresh, logout, route protection, and unauthenticated landing behavior still need specification. The existing demo logout does not sign out.
- **JWT verification:** The user reports the current signing key is EC/P-256 using ES256, with key ID `54e35632-4617-42fa-b4b8-563e15552502`. This describes the current key only: never pin or hardcode the individual key or key ID. Spring Security must use Supabase's verified public JWKS mechanism and support safe key rotation. Verify the exact JWKS URI, issuer, and applicable audience configuration before implementation; do not derive or guess them.
- **Token validation:** Verify signature, expiration, issuer, and applicable audience before reading identity from claims. Do not merely decode tokens or use a legacy shared JWT secret, private signing key, secret API key, or service-role key.
- **Identity mapping/roles:** None is evidenced. Do not invent role names or database identity fields.
- **Ownership:** Tasks are labeled “your” and saved learning appears user-specific, but there is no user ID or session identity in the models. The task privacy test is not a server authorization control.
- **Candidate behavior:** If authenticated endpoints are approved, derive identity only from a successfully validated token; return `401` for missing/invalid identity and `403` for authenticated but unauthorized access. Apply ownership on every task/save query and update.
- **Blocker:** Confirm JWKS URI, issuer, applicable audience, sign-in/session UX, stable subject mapping, per-user ownership, and RLS strategy before enabling protected user-specific operations. Do not guess missing values.

## 9. Security model

- Keep DB URL, username, and password in local/hosting environment configuration. Never use the publishable key as JDBC credentials. Do not commit credentials.
- Configure CORS from `FRONTEND_ORIGIN`, allow only that origin and the exact methods/headers the approved API needs; no wildcard origin with credentials.
- Enforce Bean Validation and the contract's state/governance rules at the server boundary. Use JPA parameter binding; never concatenate client search input into SQL.
- Return generic client-safe error messages and safe field-level validation errors. Do not expose SQL, database messages, stack traces, tokens, comments, questions, or private content in logs.
- Apply approved-content, expiry, contact release, and grounding checks server-side. Frontend governance is presentation behavior, not authorization.
- Require verified JWT signature, expiration, issuer, and applicable audience via the confirmed public JWKS mechanism. Support key rotation; never pin the current key ID or trust merely decoded claims.
- Preserve Supabase RLS and verify the actual JDBC connection role/claim propagation. Do not bypass RLS for convenience.
- Do not log Concierge questions or feedback comments. Rate limiting is recommended at the API boundary, especially for Concierge, once exposure and usage are defined.
- Do not send any user question to a third-party AI provider unless a separate provider, privacy, retention, and security review approves it.

## 10. Configuration contract

The following non-secret local connection structure was supplied by the user for the Supabase **Session Pooler**; it has not been connected to or independently verified. The password must be supplied through local secret configuration and must never appear in source, examples, documentation, logs, or commits. The username's effective RLS privileges remain unverified.

Backend:

```dotenv
SUPABASE_DB_URL=jdbc:postgresql://aws-1-ap-southeast-2.pooler.supabase.com:5432/postgres
SUPABASE_DB_USERNAME=postgres.cywmqnmmpfvilhyvhngv
SUPABASE_DB_PASSWORD=
SUPABASE_JWT_ISSUER=
SUPABASE_JWT_AUDIENCE=
FRONTEND_ORIGIN=http://localhost:4200
```

For protected API deployments, confirm the exact `SUPABASE_JWT_ISSUER`, applicable `SUPABASE_JWT_AUDIENCE`, and public JWKS URI or verified issuer-discovery configuration. Add a separate JWKS configuration variable only if required by the verified Spring Security setup. Do not guess values or pin a key.

The approved implementation should eventually use these Spring placeholders, not inline secrets:

```properties
spring.datasource.url=${SUPABASE_DB_URL}
spring.datasource.username=${SUPABASE_DB_USERNAME}
spring.datasource.password=${SUPABASE_DB_PASSWORD}
```

Frontend:

- `API_BASE_URL` is a non-secret build/runtime setting; local development may use `http://localhost:8080/api/v1`.
- No Angular environment/configuration mechanism currently exists. The recommended build-time approach is environment TypeScript files with Angular CLI `fileReplacements` in `frontend/angular.json`, confirmed against the installed Angular CLI before implementation. Do not assume `process.env` or `NG_APP_*`.
- For the selected Email Auth flow, configure `SUPABASE_URL` as `https://cywmqnmmpfvilhyvhngv.supabase.co` and supply `SUPABASE_PUBLISHABLE_KEY` through the selected local/build configuration; do not place the actual key in tracked source files. A publishable key is visible to browser users and is not a database credential. Never expose the database password, service-role key, secret API key, private signing key, or legacy JWT secret to Angular.

## 11. Error-response contract

Use one shape for API errors; `validationErrors` may be omitted when not applicable:

```json
{
  "timestamp": "2026-12-04T04:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "code": "VALIDATION_FAILED",
  "message": "The request is invalid.",
  "path": "/api/v1/tasks/skills/status",
  "validationErrors": {
    "status": "must be todo or completed"
  }
}
```

Do not return stack traces, SQL, database credentials, internal exception messages, or submitted Concierge/feedback text. Field messages should identify invalid fields without reflecting sensitive input.

## 12. Acceptance criteria

The IDs below are used in endpoint references and the traceability matrix. Criteria describe existing user-visible behavior and the candidate backend behavior needed to preserve it; unresolved production identity/content decisions remain gates.

- **REQ-001 — Routes and shell:** GIVEN the app starts, WHEN a user opens a supported workspace route, THEN the existing route/component renders; profile/settings remain clearly identified placeholders until separately approved.
- **REQ-002 — Task reads and dashboard progress:** GIVEN a valid task list, WHEN Dashboard or My Tasks loads it, THEN both show the same task state, and dashboard progress/upcoming items are computed from required tasks only.
- **REQ-003 — Task status:** GIVEN an existing task with an allowed transition, WHEN the user completes or reverses it, THEN the new state is reflected and announced; GIVEN a disallowed or failed update, THEN prior status and progress remain unchanged and retry is available.
- **REQ-004 — Learning catalog:** GIVEN approved/current recommendations, WHEN the user searches or filters by skill/level, THEN the matching catalog, dashboard cards, and counts agree; drafts, expired, or incomplete records are not returned for production.
- **REQ-005 — Saved learning:** GIVEN an authenticated user and available recommendation (auth is a gate), WHEN the user saves or unsaves it, THEN only that user's saved state changes, the action is idempotent, and failure preserves the prior visible state.
- **REQ-006 — Policies and FAQs:** GIVEN approved/current policy records, WHEN the user searches and selects a category or route query parameter, THEN matching results and empty states are correct; unapproved, incomplete, or expired content is excluded server-side.
- **REQ-007 — Key Contacts:** GIVEN approved contact records, WHEN the user searches or filters, THEN only owner-reviewed and release-approved records are shown; an email is shown only when valid and explicitly approved, otherwise the approved alternate route is used.
- **REQ-008 — Concierge grounded response:** GIVEN an approved eligible task or content record, WHEN a supported question is submitted, THEN the response is based only on that evidence, returns its source IDs and relevant existing action, and is not logged or persisted by default.
- **REQ-009 — Concierge fallback and privacy:** GIVEN a blank, unsupported, unsafe, or other-person question, WHEN submitted, THEN the service does not disclose unauthorized data and returns the documented safe fallback or client-side no-op; technical errors remain distinct and retryable. No external AI is called without separate approval.
- **REQ-010 — Feedback:** GIVEN a completed response, WHEN a user provides a valid rating and optional comment of at most 500 characters, THEN the current in-memory demo stores one minimal record per response, allows update, and does not log it; persistence remains out of scope until privacy/retention approval.
- **REQ-011 — Loading and retry:** GIVEN any existing data-loading workflow, WHEN its request is pending, fails, or succeeds, THEN the existing accessible loading, error/retry, empty, and success states remain distinguishable.
- **REQ-012 — Authentication boundary:** GIVEN Supabase Email Auth is configured, WHEN a protected API receives an expired, invalid-signature, wrong-issuer, or wrong-applicable-audience token, THEN access is denied; GIVEN a valid token, THEN only its validated identity may authorize user-scoped operations. User-specific persistence remains unavailable until identity/RLS isolation is verified. GIVEN signing keys rotate, WHEN a valid new key appears in the verified public JWKS, THEN token verification can use it without hardcoding the prior key ID.
- **REQ-013 — PostgreSQL configuration:** GIVEN required DB environment variables are absent, WHEN the backend starts, THEN it fails clearly without silently using MySQL, H2, a fake credential, or a success-shaped fallback.
- **REQ-014 — Schema and RLS:** GIVEN an approved production schema, WHEN migrations and repositories are tested, THEN schema changes are versioned with Flyway, Hibernate validates rather than updates, and PostgreSQL constraints/RLS prevent unauthorized access without using a bypass role.

## 13. Open questions and blockers

1. **Authentication — provider and signing algorithm resolved; verification and UX remain open.** Email Auth with confirmation is selected; anonymous and social providers are excluded. The current user-reported signing key is ES256/EC/P-256. Verify the exact public JWKS URI, issuer, applicable audience, and safe key rotation; decide sign-in/registration and confirmation/redirect UX, session refresh/logout, and unauthenticated routing. Do not pin a key.
2. **Authoritative task source — critical and undecided.** The user has not decided whether the six hard-coded tasks are illustrative only or should become real task records. Who assigns/edits them? What persistence and ownership policy applies? There is no task administration or source system in the repo.
3. **Content source and approval — deferred by decision.** The user selected keeping the current sample content demo-only and not seeding it in production. If production content APIs are later required, supply owner-approved learning, policies, and contacts, including owners, sources, review dates, expiry, grounding decisions, and contact release/email approvals. Content read authentication remains undecided.
4. **Concierge scope — decided/deferred.** The user selected keeping the current deterministic Concierge as a frontend demo. No backend Concierge endpoint or AI provider is in this plan unless a later scope change is approved.
5. **Feedback persistence — decided/deferred.** The user selected keeping feedback frontend-only and session-only. No backend endpoint, table, or persistence is in this plan unless a later privacy/retention approval and scope change are made.
6. **Database access — local target resolved, connection and privileges unverified.** The user supplied a Session Pooler JDBC URL and username; the password must be provided locally, not in this document. Verify TLS/SSL requirements, connection and effective role privileges before any approved live use. The supplied username is not evidence that RLS is enforced.
7. **RLS/identity mapping — blocking for all user-specific persistence.** Define and test subject-to-database mapping, policies, a non-bypass effective role, transaction-local context propagation and cleanup, and behavior on pooled connection reuse. Do not assume JDBC automatically applies browser JWT claims or `auth.uid()`.
8. **Deployment — open.** Production API host/origin, TLS/secret management, and deployment process are not documented. `FRONTEND_ORIGIN` can be set for local development but is not a production decision.
9. **Compatibility/testing — open.** Confirm available Java 21/Maven and Docker/PostgreSQL test environment. Keep tests isolated; do not use live Supabase for destructive testing.
10. **Scope conflicts.** Existing state resets on reload, while backend persistence would change that behavior. Preserve existing behavior only for the demo or intentionally make approved user data persistent after sign-in; product approval is needed.

### Readiness after this approval gate

- **Resolved by user:** Email Auth/provider configuration and MVP exclusions; current ES256/P-256 signing-key characteristics; Session Pooler connection structure and local secret handling; demo-only content; frontend-only Concierge and session-only feedback.
- **Independently preparable only after explicit implementation approval:** PostgreSQL/Flyway dependency and environment scaffolding, isolated database-test setup, frontend API configuration, and generic DTO/error/CORS test scaffolding. Email Auth/JWT work can be prepared with isolated fixtures and a test JWKS, but production validation configuration and real sign-in require verified endpoints and UX decisions. None of this authorizes a live Supabase connection or migration.
- **Must wait:** Task-backed functionality needs a task source and assignment/ownership decision. All user-specific persistence, including saved learning, needs verified identity mapping, a non-bypass effective role and tested RLS propagation. Production content reads need approved content and an access policy. Live integration needs separately approved access, the local password, and verified connection/role/TLS configuration.

## 14. Traceability matrix

“Candidate” means no implementation is authorized until the relevant decision in Section 13 is resolved.

| Requirement ID | Frontend evidence | Endpoint | DTO | Entity/database object | Backend implementation | Backend test | Frontend integration | Acceptance |
|---|---|---|---|---|---|---|---|---|
| REQ-001 | `frontend/src/app/app.routes.ts`, `app.ts` | None; routes remain Angular-owned | None | None | No route rewrite | Existing route/app specs | None | REQ-001 |
| REQ-002 | Dashboard/task services and models | Candidate API-001 | `Task` | Candidate `Task` | Task repository/service/controller; identity gate | Service/controller and ownership tests after approval | Dashboard + task typed service | REQ-002 |
| REQ-003 | `TaskService.saveStatus()` | Candidate API-002 | `TaskStatusRequest`, `Task` | Candidate `Task` | Validated status transition service | Allowed/disallowed, missing ID, no-change, failure tests | Task update method | REQ-003 |
| REQ-004 | Learning service/model/card | Candidate API-003 | `LearningRecommendationResponse` | Candidate `LearningRecommendation` | Governance-filtered read service/controller | Eligibility/expiry and response contract tests | Learning service and dashboard cards | REQ-004 |
| REQ-005 | Learning service/card | Candidate APIs 004–005 | `SavedLearningResponse` | Candidate `SavedLearning` | Authenticated per-user save service/repository | Isolation, idempotency, and save failure tests | Learning card save state | REQ-005 |
| REQ-006 | Policy service/component | Candidate API-006 | `PolicyItemResponse` | Candidate `PolicyContent` | Governance-filtered read service/controller | Ineligible/expired exclusion tests | Policy service | REQ-006 |
| REQ-007 | Contact service/model/component | Candidate API-007 | `ReleasedContactResponse` | Candidate `ContactDirectoryEntry` | Contact release service/controller | Review, email, RLS/access eligibility tests | Contacts service | REQ-007 |
| REQ-008 | Concierge service/model/component | None; frontend demo retained | Existing `ConciergeResponse` | None | No backend implementation | Existing local service tests | None | REQ-008 |
| REQ-009 | Concierge intent/fallback tests | None; frontend demo retained | Existing `ConciergeResponse` | None | No backend implementation | Existing local service tests | None | REQ-009 |
| REQ-010 | Feedback service/component/docs | None proposed | Existing feedback types remain frontend-only | None | No backend implementation | Existing in-memory tests | None | REQ-010 |
| REQ-011 | All feature component templates/tests | Applies to candidate read/write endpoints | Existing typed responses | Per approved feature | Error mapping and status behavior | Controller/error-handler tests | Preserve current accessible UI states | REQ-011 |
| REQ-012 | Demo user/account menu/app tests | Applies to APIs 001–007 as decided | Validated authenticated principal | Identity-to-database mapping unresolved | Spring Security after implementation approval | JWT/rotation, ownership, RLS tests | Email Auth and bearer token integration after UX decisions | REQ-012 |
| REQ-013 | `backend/pom.xml`, `application.properties` | N/A | N/A | PostgreSQL schema | PostgreSQL driver/Flyway/env config | Startup missing-env and isolated DB tests | N/A | REQ-013 |
| REQ-014 | No existing migration/RLS code | Applies to persisted candidate data | N/A | Approved migration set | Flyway, repositories, RLS integration | Migration validation and isolation tests | N/A | REQ-014 |

## Review summary

- **Confirmed requirements:** Preserve existing routes and user-visible loading/error behavior; source task/recommendation/policy/contact structures from current TypeScript models; enforce governance and task transition rules on the server if integrated. Per-user data requires Supabase Auth. User decisions retain sample content as demo-only, Concierge as frontend-only, and feedback as session-only.
- **Proposed architecture:** Angular → Supabase Email Auth → Spring Boot REST → Supabase Session Pooler/PostgreSQL. A publishable key is needed for the browser Auth integration; it is not a database credential.
- **Assumptions:** Existing static module navigation stays in Angular; current demo samples are not production data; client-side search/filtering stays unless a measured need justifies server queries; no real user-specific data is served until ownership is secured.
- **Blockers:** Verified JWKS URI/issuer/applicable audience and sign-in/session UX; identity/RLS mapping and effective DB role; real task source; locally provisioned password and verified pooler connection/TLS; approved production content and access policy if content APIs are enabled; deployment origin. Concierge and feedback backend persistence remain out of scope.
- **Files proposed for creation during implementation:** PostgreSQL/Flyway migration(s); backend config/controller/DTO/entity/exception/mapper/repository/service and (conditional) security classes; backend `.env.example`; Angular environment config and typed API services/specs; optional isolated test config/dependencies.
- **Files proposed for modification during implementation:** `backend/pom.xml`, backend application properties and tests; `frontend/angular.json`, `frontend/src/app/app.config.ts`, only feature services/models/components directly integrated; `README.md`; root `.gitignore` (correct example exception). No frontend routes/styles are proposed for redesign.
- **No implementation files were changed during discovery.** Only this specification and the implementation plan are being created before the approval gate.
