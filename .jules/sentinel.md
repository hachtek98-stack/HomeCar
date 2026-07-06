## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2024-05-24 - IDOR on Push Token Endpoint
**Vulnerability:** The `/api/users/:id/token` endpoint allowed any user to update the push token of any other user by simply guessing their ID, due to a lack of authentication/authorization.
**Learning:** In the absence of a formal session-based authentication system, simply enforcing query parameters only shifts IDOR to an enumeration vulnerability. True IDOR mitigation requires enforcing secondary verification factors.
**Prevention:** Require a secondary, non-public verification factor, such as a user's `phone` number, in the request payload and validate it against the database record before allowing modifications.
