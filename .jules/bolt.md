## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-06-29 - Backend Request Filtering Optimization
**Learning:** Returning unpaginated, unfiltered database tables containing large base64 strings (like `prescriptionImage`) causes massive network payloads and memory bloat on mobile clients, particularly for users with broad access (like nurses).
**Action:** Always apply strict database-level filtering using query parameters combined with individual column indices to optimize the payload size before it hits the network.
