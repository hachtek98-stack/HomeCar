## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-13 - [Optimize Request Payloads with DB Filtering & Indexing]
**Learning:** Returning massive payloads with large base64 strings (like `prescriptionImage`) for an entire table causes significant backend/network bottlenecks. Additionally, when optimizing SQLite database queries with `OR` conditions, individual indices for each column are required rather than a single composite index to ensure the query planner can utilize them efficiently.
**Action:** Always enforce strict database-level filtering (e.g., by `nurseId` or `patientId`) for requests involving large payloads, rather than fetching all rows and filtering on the client. Add individual indices for columns used in `OR` clauses (`status`, `nurseId`).
