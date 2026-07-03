## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2026-05-24 - IDOR on Push Token Endpoint
**Vulnerability:** The `/api/users/:id/token` endpoint allowed unauthenticated push token updates for any user by guessing their `id` (Insecure Direct Object Reference).
**Learning:** In the absence of a formal session-based authentication system, using only the `id` parameter leaves endpoints vulnerable.
**Prevention:** True IDOR mitigation requires enforcing secondary verification factors, such as a user's `phone` number, to ensure the requester actually owns the account they are modifying.
