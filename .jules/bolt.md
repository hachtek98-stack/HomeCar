## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-23 - [Payload and Database Optimization]
**Learning:** Returning all rows with large base64 text columns (like `prescriptionImage`) and filtering purely on the client causes massive payload bandwidth waste. When shifting filters to the backend to reduce payload size, specifically when using `OR` conditions in SQLite (e.g., `WHERE r.status = 'paid' OR r.nurseId = ?`), creating individual indices for each column rather than a composite index ensures the query planner can utilize them efficiently.
**Action:** Always filter large text-column payloads on the database level first using role-based filters and appropriate individual indices.
