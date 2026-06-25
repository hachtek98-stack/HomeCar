## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2025-02-27 - IDOR in Push Token Update
**Vulnerability:** The `/api/users/:id/token` endpoint was vulnerable to Insecure Direct Object Reference (IDOR). Any user could update the push token of another user by simply modifying the user ID in the endpoint URL because there was no authentication check.
**Learning:** In the absence of formal session-based authentication (where operations can be implicitly tied to the logged-in user), relying solely on an unguessable user ID in a public API is dangerous.
**Prevention:** Mitigate IDOR by requiring a secondary, known unique identifier (such as the user's phone number) in the request payload and validating the update against both the ID and the unique identifier.
