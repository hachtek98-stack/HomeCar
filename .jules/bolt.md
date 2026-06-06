## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2023-10-24 - [Database Indexing and Payload Optimization]
**Learning:** Returning massive payloads (like raw base64 images) across the network significantly degrades performance. Furthermore, using `OR` conditions without appropriate indices forces full table scans.
**Action:** Implement strict database-level filtering using server-side parameters (like `nurseId`) to reduce network payloads, and create individual indices for each column queried with an `OR` condition.
