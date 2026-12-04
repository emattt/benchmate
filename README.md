# BenchmateAi

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 22.3.0.

## Backend foundation

The existing `backend/` project uses Java 21, Spring Boot, PostgreSQL and Flyway. Configure `SUPABASE_DB_URL`, `SUPABASE_DB_USERNAME` and `SUPABASE_DB_PASSWORD` as process environment variables; `backend/.env.example` contains non-secret examples. Spring Boot does not automatically load `.env` files. Keep the password in a local secret manager or environment, not in source control.

The supplied local connection target uses the Supabase Session Pooler. Its effective database role and RLS identity propagation are not yet verified; do not use it for user-specific persistence until those decisions are resolved. Live Supabase connections and migrations require separate authorization.

From `backend/`, run `mvn clean test` and `mvn clean package`. The context smoke test disables the database, JPA and Flyway; it does not verify PostgreSQL or migrations. There are no business migrations yet. Future persistence integration tests must use an isolated PostgreSQL instance, not live Supabase.

Authentication, CORS, task APIs and frontend integration are not implemented by this foundation.

## Storefront dashboard

US-01 uses mock data from `src/app/features/dashboard/dashboard.service.ts`. Dashboard and My Tasks share the task state in `src/app/features/tasks/task.service.ts`; progress and remaining counts use required tasks only. Task changes last for the current browser session and are reset on page reload. Other unfinished workspace routes are placeholders for future stories.

To test the error and retry state, temporarily set `failuresRemaining` in `DashboardService` to `1`. The first request will fail and Retry will make another request. Set it back to `0` after testing.

For My Tasks, set `loadFailuresRemaining` or `saveFailuresRemaining` in `TaskService` to `1` to simulate one failed load or save. A failed save does not change task state or progress; the action can be retried. Set the counters back to `0` after testing.

## Learning recommendations

The Dashboard and Learning page share recommendations and saved IDs from `src/app/features/learning/learning.service.ts`. Saved state lasts for the current session and resets on page reload. Set `loadFailuresRemaining` or `saveFailuresRemaining` to `1` to simulate a failed request; failed saves and removals preserve the previous state.

Course destination URLs are configured in the same service. The existing AI and Angular URLs are retained but require approval; Azure and TypeScript have no destination configured. The former Azure URL returned 404. Add approved URLs before making those resources available.

## Policies and FAQs

The Policies & FAQs page uses demo content from `src/app/features/policies/policy.service.ts`; it is not verified organizational policy. Set `loadFailuresRemaining` to `1` to test load failure and Retry.

Policy grounding uses `PolicyService.getApprovedGroundingContent()` and the shared production and grounding eligibility rules. Demo items are not grounding-enabled. Frontend filtering is not a security boundary; production must independently enforce these rules before content reaches a chatbot.

## Demo AI Concierge

The Concierge is a deterministic frontend demo, not a live AI. `src/app/features/concierge/concierge.service.ts` uses current demo-user task data and the governed learning, policy, and contact grounding selectors. The supplied demo content is not production- or grounding-approved, so learning, policy, and contact questions currently use the safe fallback. Questions remain in component memory and are not logged or persisted. Set `failuresRemaining` in `ConciergeService` to `1` to exercise the technical error and retry state.

A future grounded backend can replace the response service behind its structured response model. Production must authorize access to the current user's data and enforce policy approval and grounding eligibility server-side; frontend filtering and demo intent matching are not security boundaries.

## Key Contacts

The directory and Concierge use `src/app/features/contacts/contacts.service.ts`. The six supplied records and their review flags are simulated demo data, not evidence of actual owner review or production approval. They appear in development reviewer mode but not the production released directory or Concierge. No email addresses are configured; reviewer cards use their configured internal support routes instead. Set `loadFailuresRemaining` to `1` to exercise load failure and Retry.

Before release, an owner must review real contact data and approved methods. The production backend or retrieval layer must enforce owner review and release approval independently before returning contacts to the directory or Concierge; frontend filtering alone is not a security boundary.

## Content governance

See [the manual content governance process](docs/content-governance.md). Development builds show reviewer status; production builds show only eligible content. The supplied learning and contact records lack verified owners and review dates and are not production-approved.

## Accessibility

See [the accessibility checklist](docs/accessibility.md) for the WCAG 2.1 AA target, implemented support, and remaining manual verification.

## Feedback

See [demo feedback capture](docs/feedback.md) for the session-only storage and privacy limitations.

## Account menu

The header account menu links to placeholder Profile and Settings pages. Authentication is not configured, so Logout displays a demo notice and does not end a session or redirect.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
