## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-05-23 - [Database Payload & Indexing Optimization]
**Learning:** Returning large base64 strings for all rows causes massive API payloads. Also, optimizing SQLite queries with `OR` conditions requires individual column indices rather than composite indices to be efficient.
**Action:** Always filter queries severely to only return necessary base64 encoded data to clients and create indices on all fields used in OR clauses (e.g. `status` and `nurseId`).
