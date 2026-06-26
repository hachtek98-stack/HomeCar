## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2026-05-24 - IDOR in GET /api/requests
**Vulnerability:** The `/api/requests` endpoint allowed any unauthenticated or unauthorized user to query all requests if no `patientId` was provided, leading to an Insecure Direct Object Reference (IDOR) and Excessive Data Exposure.
**Learning:** Relying on client-side filtering while the API returns unfiltered data exposes sensitive info (like large base64 images and statuses). Always enforce strict role-based filtering on the backend.
**Prevention:** Enforce required identifiers (`patientId` or `nurseId`) at the endpoint level and construct database queries to strictly limit scope based on those identifiers.
