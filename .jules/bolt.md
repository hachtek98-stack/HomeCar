## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.
## 2024-05-28 - [Base64 Database Payload Bottleneck]
**Learning:** Storing massive base64 image strings directly alongside queryable entity metadata causes severe network and memory bottlenecks if client-side filtering is relied upon for large datasets.
**Action:** Always implement explicit server-side database pre-filtering (e.g., using WHERE clauses) before sending entities with embedded base64 assets over the network to mitigate payload bloat.
