## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2024-06-02 - Prevent Mass Data Exposure via IDOR in Lists
**Vulnerability:** The `/api/requests` endpoint blindly returned all records (including large base64 strings and all patient data) to any user if `patientId` was omitted, resulting in severe IDOR and mass data exposure. The frontend attempted to filter this client-side for nurses.
**Learning:** Client-side filtering is fundamentally insecure for access control. Returning large payloads containing unassigned PII and massive base64 image strings poses severe performance and privacy risks, particularly on mobile network connections.
**Prevention:** Always enforce strict role-based access controls via mandatory query parameters (e.g., `patientId` or `nurseId`) at the endpoint level. Use SQL `WHERE` clauses to immediately restrict the payload to only the rows the user is authorized to view.
