## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2026-05-23 - Insecure Direct Object Reference (IDOR) on Token Update
**Vulnerability:** The /api/users/:id/token endpoint relied solely on sequential IDs in the URL to update push tokens, allowing any user to overwrite another's token by iterating IDs.
**Learning:** In the absence of session-based authentication, relying only on easily guessable IDs for user-specific state changes leads to IDOR.
**Prevention:** Enforce a secondary verification factor, such as a phone number associated with the user, alongside the ID to authenticate the request.
