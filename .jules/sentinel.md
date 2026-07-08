## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2024-05-23 - Prevent IDOR on Push Token Updates
**Vulnerability:** The `/api/users/:id/token` endpoint allowed updating push tokens based solely on the user ID, creating an IDOR vulnerability.
**Learning:** In the absence of session-based authentication, enforcing a secondary verification factor like `phone` mitigates IDOR by requiring knowledge of private user data.
**Prevention:** Always require a secondary verification factor when performing sensitive actions in unauthenticated APIs.
