## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-24 - [Database-Level Filtering for Large Payloads]
**Learning:** Transferring large payloads (like base64 image strings) over the API and filtering them on the client causes severe memory and bandwidth bottlenecks.
**Action:** Always enforce strict database-level filtering using WHERE clauses combined with individual indices (especially for OR conditions) rather than fetching all rows and filtering on the client.
