## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-26 - [Backend Optimization: Payload Reduction via DB Filtering]
**Learning:** Returning all rows with large `base64` fields to the frontend and relying on client-side array filtering creates massive, unoptimized API payloads and memory overhead. Additionally, optimizing SQLite queries that use `OR` conditions requires individual indices on each column involved rather than composite indices.
**Action:** Always shift filtering logic to the database query (using appropriate `WHERE` clauses) and ensure proper table indices are created. When optimizing queries with `OR` conditions, create single-column indices for each field.
