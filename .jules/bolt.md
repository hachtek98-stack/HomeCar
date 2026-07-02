## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-07-02 - [Backend Pre-filtering for Large Payloads]
**Learning:** Returning all records to the client and filtering them in memory is a massive performance bottleneck when rows contain large fields (like base64 image strings).
**Action:** Always pre-filter data at the database level to minimize network payload size and client-side memory usage, while retaining client-side filters if the DB query acts as a broader pre-filter.
