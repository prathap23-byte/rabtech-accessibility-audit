# Architecture overview

## Boundaries
- **client/** contains the browser-facing HTML, styles, and interaction code. It calls the API over HTTP and does not own persistence or validation rules.
- **server/** exposes the JSON API, validates incoming data, and owns server-side state. The starter stores findings in memory for demonstration; data resets when the server restarts.
- **docs/** contains the audit methodology, architecture decisions, and setup guidance.
- **tests/** is reserved for end-to-end and cross-workspace tests. Unit tests currently live beside the server module for Node's built-in test runner.

## First vertical feature slice: create an audit finding
1. A user enters a title and observation in the client form.
2. `client/src/app.js` sends `POST /api/findings`.
3. `server/src/index.js` validates the JSON payload.
4. The server returns the created finding with HTTP 201.
5. The client renders the returned finding using text nodes (not HTML string injection) and announces status with an aria-live region.

## Future production boundaries
Replace in-memory storage with a database; add authentication/authorization before multi-user use; add request-size limits, structured logging, CSRF/CORS policy appropriate to deployment, and integration tests.
