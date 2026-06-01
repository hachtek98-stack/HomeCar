## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.
## 2026-06-01 - [Optimize massive API payloads with DB filtering]
**Learning:** Returning all rows with large base64 image strings to the client for local filtering causes severe network bottlenecks.
**Action:** Always implement strict database-level filtering using WHERE clauses (e.g., by `nurseId` or `patientId`) combined with indices on queried columns before sending large payloads over the network.
