## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-05-23 - [Large Payload DB Pre-filtering]
**Learning:** Returning un-filtered rows with large `base64` image strings (e.g., `prescriptionImage`) for all users causes severe network payload bottlenecks. Additionally, SQLite requires individual indices on each column used in an `OR` query (e.g., `status` and `nurseId`) to effectively use the query planner.
**Action:** Pre-filter large payloads at the database level using `OR` conditions with dedicated indices, while keeping strict state-based filtering on the client side to avoid regressions.
