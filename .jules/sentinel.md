## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2026-07-01 - IDOR Vulnerability in Push Token Endpoint
**Vulnerability:** The `/api/users/:id/token` endpoint allowed unauthenticated updating of any user's push token, leading to an Insecure Direct Object Reference (IDOR) where attackers could intercept notifications.
**Learning:** In the absence of a formal session-based authentication system, relying solely on an enumeration-prone ID in the URL allows unauthorized modifications.
**Prevention:** True IDOR mitigation in this architecture requires enforcing secondary verification factors, such as passing and verifying a user's `phone` number alongside the user ID.
