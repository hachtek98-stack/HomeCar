## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).
## 2024-05-23 - Fix IDOR and Massive Payload Vulnerability in Requests API
**Vulnerability:** The `/api/requests` GET endpoint allowed querying without `patientId` or `nurseId`, returning all requests in the database, including massive base64 image strings, causing an IDOR vulnerability and data exposure.
**Learning:** Endpoints returning sensitive or large data must strictly enforce role-based context at the database level rather than depending on the client to provide optional filters or filtering entirely client-side.
**Prevention:** Always enforce authorization context (like requiring `patientId` or `nurseId`) server-side and validate them before executing the database query.
