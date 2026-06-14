## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-14 - [Database Indexing and Payload Optimization]
**Learning:** The database schema stored large base64 strings (`prescriptionImage`) in the `requests` table. Without filtering, nurses were receiving massive, unnecessary payloads over the network. Additionally, when optimizing SQLite database queries with `OR` conditions (e.g., `status = 'paid' OR nurseId = ?`), creating individual indices for each column is required rather than a single composite index to ensure the query planner can utilize them efficiently.
**Action:** Always use strict database-level filtering combined with individual column indices when querying large tables, rather than fetching all rows and filtering them on the client, to drastically reduce network load and memory usage.
