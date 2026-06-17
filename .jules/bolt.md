## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-23 - [Database Payload & Indexing Bottleneck]
**Learning:** The database schema stores large base64 strings (`prescriptionImage`) directly in the `requests` table. Fetching all rows to filter them on the client causes massive, unnecessary API payloads. Furthermore, when optimizing SQLite database queries with `OR` conditions (e.g., `status = 'paid' OR nurseId = ?`), creating individual indices for each column is more efficient than a single composite index because it allows the query planner to utilize them efficiently.
**Action:** Always use strict database-level filtering combined with individual appropriate indices, rather than fetching all rows and filtering them on the client.
