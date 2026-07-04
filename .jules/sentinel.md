## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2026-07-04 - IDOR in Sessionless Push Token Update
**Vulnerability:** The /api/users/:id/token endpoint allowed unauthenticated users to overwrite any other user's push token by simply enumerating the ID parameter in the URL.
**Learning:** In the absence of a formal session-based authentication system, simply relying on an easily guessable ID parameter is insufficient. True IDOR mitigation requires enforcing secondary verification factors that an attacker cannot easily guess.
**Prevention:** Require a secondary identity factor, such as a user's phone number, to be provided in the request body and validate it alongside the ID during database updates.
