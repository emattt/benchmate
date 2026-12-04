# Demo Feedback

Feedback is a frontend-only demo. `FeedbackService` holds one in-memory record per completed Concierge response for the active SPA session. It survives route navigation while the application remains open, but disappears after a full refresh. It is not sent to an external system or used to change Concierge answers.

Each submitted record contains a feedback ID, response ID, rating, optional comment, source type, creation timestamp, and submission status. Questions, full answers, user identity, and chat history are not copied into feedback records. Comments are user-entered text and must not be logged or sent automatically to analytics. The interface asks users not to include personal, confidential, or sensitive information; this is not a guarantee of detection.

For development testing, set `failuresRemaining` in `FeedbackService` to `1` to simulate one capture failure. The form retains its rating and comment for Retry. The service's in-memory `records` collection is available for tests and development inspection; do not dump comments to the console.

Production use requires an approved backend or storage design, access controls, retention policy, and privacy review. Product Owner reporting and dashboards are outside this MVP.