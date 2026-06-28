## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2026-06-28 - Mitigated IDOR in Push Token Registration
**Vulnerability:** The `/api/users/:id/token` endpoint was vulnerable to Insecure Direct Object Reference (IDOR) because it only required an `id` parameter, allowing anyone to modify another user's push token.
**Learning:** In architectures without session-based authentication, relying solely on sequential IDs in API requests exposes endpoints to enumeration and IDOR attacks.
**Prevention:** Always enforce a secondary, non-public verification factor (such as the user's phone number) in the request payload when making state-changing API calls without an authorization header.
