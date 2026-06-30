## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2024-06-30 - Mitigating IDOR without Sessions
**Vulnerability:** The `/api/users/:id/token` endpoint was vulnerable to Insecure Direct Object Reference (IDOR), allowing anyone to overwrite another user's push token by simply enumerating the `id`.
**Learning:** In the absence of a formal session-based authentication system, relying solely on sequential IDs in paths or queries exposes the system to IDOR and enumeration vulnerabilities.
**Prevention:** Enforce secondary verification factors (like the user's phone number) on sensitive endpoints to validate authorization when session tokens are unavailable.
