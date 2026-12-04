# Content Governance

This MVP uses mock content in `src/app/features/policies/policy.service.ts`, `src/app/features/learning/learning.service.ts`, and `src/app/features/contacts/contacts.service.ts`. Policies and FAQs share the policy model. Existing IDs are stable; saved learning uses those IDs. Demo records and simulated review flags are not evidence of real organizational approval.

Governance fields and eligibility rules are defined in `src/app/core/content-governance.ts`. Development builds use Angular's development mode to show reviewer statuses and incomplete metadata; production builds display only eligible content. This setting is a UI convenience, not reviewer authorization. No query parameter grants reviewer access.

Production eligibility requires an approved status, nonempty owner and source, a valid ISO `YYYY-MM-DD` last-reviewed date, explicit production approval, and no expiry. A supplied review-due date expires after that UTC calendar date; an invalid date fails closed. There is no universal review period: without a due date, the owner must explicitly set outdated content to `expired` or `unapproved`. Grounding additionally requires explicit grounding approval. Contacts also require owner review, release approval, and a reviewed status.

## Manual Update Workflow

1. Identify the policy, FAQ, learning item, or contact by its stable ID in the relevant service.
2. Update the necessary content without changing the ID unless it is genuinely a new record.
3. Confirm the responsible owner; do not invent one.
4. Confirm the original or approved source; retain the specific provider where applicable.
5. During editing set `contentStatus` to `draft`, `approvedForProduction` to `false`, and `approvedForGrounding` to `false`.
6. The owner or designated reviewer checks accuracy, wording, source validity, links or contact methods, privacy, and suitability for grounding.
7. After review, set `lastReviewed` to the actual review date and `reviewDueDate` if applicable. Record the contact-specific review fields where required.
8. Only after approval set `contentStatus` to `approved` and `approvedForProduction` to `true`. Set `approvedForGrounding` to `true` only when suitable for Concierge. Contacts additionally require `reviewStatus: 'reviewed'`, `reviewedByOwner: true`, and `releaseApproved: true`.
9. Verify display, search, filters, links, contact methods, reviewer labels, and Concierge grounding. Check that drafts and expired records are excluded from production.
10. Run `npm run build` and `npm test -- --watch=false`. Run the relevant feature tests during review as needed.
11. Merge and release the reviewed change using the team's established process.
12. When content becomes outdated, set its status to `expired` or `unapproved`, disable production and grounding approval, and verify exclusion from Concierge. Retain the record for traceability unless deletion is required.
13. To roll back, restore the previously reviewed version through the existing source-control review process. Revalidate its approval, metadata, due date, contact release fields, and tests before permitting grounding again.

## Release Checklist

- Stable ID retained.
- Owner, source, status, and valid last-reviewed date present.
- Review-due date evaluated if applicable.
- Links and contact methods verified.
- Production approval and, where appropriate, grounding approval explicitly set.
- Contact owner-review and release checks completed where applicable.
- Draft, expired, unapproved, or incomplete content excluded from production and grounding.
- Search, filtering, and Concierge grounding tested.
- Build and tests pass.

## Production Boundary

Angular filtering is not a production security boundary. A production backend, content API, or retrieval pipeline must independently validate metadata, approval, expiry, contact release requirements, and authorization before sending content to users or Concierge:

Content repository -> server-side governance validation -> approved/current grounding index -> AI Concierge.

Do not rely only on client-side filtering. Diagnostics should contain only safe metadata such as an ID, content type, missing fields, and eligibility outcome; avoid logging full content or user questions.