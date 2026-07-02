## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2026-05-23 - IDOR in Push Token Update
**Vulnerability:** The `/api/users/:id/token` endpoint allowed any user to update the push token of any other user by simply knowing their ID, as it lacked secondary verification.
**Learning:** In the absence of a formal session-based authentication system, relying solely on user IDs in URLs or bodies leads to Insecure Direct Object Reference (IDOR) vulnerabilities.
**Prevention:** Enforce secondary verification factors, such as a user's phone number, in conjunction with their ID to ensure the requester is authorized to modify the resource.
