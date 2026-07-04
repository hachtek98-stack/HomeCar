## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.
## 2026-05-24 - [Optimize Large Payloads by Backend Filtering]
**Learning:** Sending unfiltered database records containing large base64 image strings to clients and relying on frontend filtering causes severe payload bloat and high memory usage.
**Action:** Always shift dataset filtering (especially those containing large BLOB/base64 fields) to the backend API to minimize network transfer size and client memory footprint.
