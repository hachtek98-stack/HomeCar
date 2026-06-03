## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.
## 2026-06-03 - Optimize Large Payloads and Filtering with Database Indexes
**Learning:** Returning unneeded rows with massive payloads (like base64 `prescriptionImage` fields) via REST API without server-side filtering results in unnecessary memory usage, serialization/deserialization overhead, and severe bandwidth bottlenecks.
**Action:** Always filter data as early as possible (at the database query level) based on the user's role before returning it to the client, especially when the payload contains large fields like base64 images. Ensure relevant database indices are present to speed up query execution time.
