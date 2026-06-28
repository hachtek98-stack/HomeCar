## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-06-28 - [Massive API Payloads and Base64 Strings]
**Learning:** Storing large base64 strings (like `prescriptionImage`) directly in main database tables can lead to massive API payloads if rows are fetched without strict filtering. Relying on client-side filtering causes a severe performance bottleneck as the data scales.
**Action:** Always enforce strict database-level filtering (e.g., by `nurseId` or `patientId`) combined with appropriate indices, especially for tables containing large text or blob columns, rather than fetching all rows and filtering on the client.
