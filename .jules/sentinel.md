## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).

## 2024-06-27 - Mitigating IDOR without session authentication
**Vulnerability:** Endpoints such as /api/requests and /api/users/:id/token allowed unauthenticated direct object referencing by manipulating IDs, leading to potential data exposure or unauthorized mutation.
**Learning:** In simple architectures without formal session-based authentication, relying solely on primary key IDs exposes the application to IDOR vulnerabilities.
**Prevention:** Enforce required query parameters for data fetching and require secondary verification factors (such as a user's phone number) for mutations to ensure the requester has authorized access.
