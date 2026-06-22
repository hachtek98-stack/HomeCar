## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-22 - [Backend Data Filtering for Large Payloads]
**Learning:** Shifting primary data filtering to the backend avoids massive API payloads, especially when dealing with large Base64 fields (like prescriptionImages) stored directly in database tables. Combining this with individual database indices optimizes queries significantly.
**Action:** Always filter data closely matching UI business logic on the backend (using optimized indices) rather than fetching all rows and filtering them on the client.
