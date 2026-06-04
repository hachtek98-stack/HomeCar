## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-06-04 - Server-Side Filtering for Large Payloads
**Learning:** Returning full table data to the client and relying on client-side filtering (`Array.prototype.filter`) is a major performance bottleneck when rows contain large payloads, such as base64 encoded strings (`prescriptionImage`). This bloats API response times, consumes excessive network bandwidth, and increases client memory footprint.
**Action:** Always filter data at the database query level (server-side) using parameterized SQL `WHERE` clauses, particularly when dealing with large objects. Additionally, ensure proper indices (e.g., `nurseId`, `patientId`, `status`) are created to optimize these queries on the backend.
