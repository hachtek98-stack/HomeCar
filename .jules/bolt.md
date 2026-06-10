## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-10 - [Database Payload & Indexing Optimization]
**Learning:** Returning large table rows (like base64 image strings) without restrictive `WHERE` clauses creates massive network payloads, severely degrading performance. Additionally, when using SQLite queries with `OR` conditions (e.g., `status = 'paid' OR nurseId = ?`), creating individual indices on each column allows the query planner to efficiently filter rows, rather than relying on a composite index that might fail to trigger.
**Action:** Always strictly filter database responses at the query level (e.g., passing explicit `nurseId` / `patientId` filters) rather than fetching all rows and filtering on the client. Add individual indices to columns heavily used in `OR` filters to prevent full table scans on large data.
