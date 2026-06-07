## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-24 - [API Payload Optimization]
**Learning:** The database schema stores large base64 strings (like `prescriptionImage`) directly in the `requests` table. Returning all rows to the client and filtering them there results in a massive API payload, creating a significant performance bottleneck over the network.
**Action:** Always implement strict database-level filtering (e.g., by `nurseId` or `patientId`) combined with appropriate individual indices (for queries with OR conditions) to minimize payload size and improve API response times.
