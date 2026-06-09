## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-09 - [SQLite Payload Optimization and Indexing]
**Learning:** Fetching large base64 image strings from SQLite without strict database-level filtering creates massive, slow API payloads. Furthermore, when optimizing database queries with `OR` conditions (e.g., `status = 'paid' OR nurseId = ?`), using a single composite index is inefficient.
**Action:** Always filter rows on the backend strictly by user criteria before returning them to the client, and create individual database indices for each column involved in an `OR` condition to ensure the query planner uses them effectively.
