# Security and Privacy

- Enforce Supabase RLS for every table and storage bucket containing user or moderation data.
- Verify moderator permissions server-side; never trust client-provided role claims.
- Define user-generated content reporting, abuse response, moderation audit and appeal processes.
- Protect account/session data and avoid exposing service-role keys to the browser.
- Minimize personal data, define retention and deletion, and publish a privacy notice.
- Validate uploaded resources and links; restrict file size and content types.
- Add rate limits, input validation, safe error handling and private vulnerability disclosure instructions.

No security certification is implied by this document.
