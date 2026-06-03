## 2026-05-23 - Excessive Data Exposure in API
**Vulnerability:** The `/api/requests` endpoint was returning sensitive `patientPhone` numbers in the response to all users.
**Learning:** Returning all columns or directly mapping joins can expose Personally Identifiable Information (PII) if there is no role-based or status-based check on the backend.
**Prevention:** Mask PII at the database level by conditionally selecting values based on user role and request status (e.g. `CASE WHEN r.status = 'confirmed' THEN u.phone ELSE NULL END`).
## 2026-06-03 - Raw Database Error Exposure in Express API
**Vulnerability:** The Express API was returning raw database error messages directly to the client (e.g., `res.status(500).json({ error: err.message })`).
**Learning:** Returning `err.message` from `sqlite3` or other database drivers can leak internal details such as table schemas, SQL syntax, or even values from failed operations, which an attacker could use to perform enumeration or craft SQL injection attacks.
**Prevention:** Always log the full error object server-side for debugging (e.g., `console.error(err)`) and return a generic `Internal server error` message to the client.
