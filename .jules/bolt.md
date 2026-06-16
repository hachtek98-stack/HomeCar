## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-16 - Database Level Filtering
**Learning:** The database schema stores large base64 strings (like prescriptionImage) directly in the requests table. Fetching all rows to filter on the client causes massive API payloads.
**Action:** To avoid massive API payloads, always use strict database-level filtering (e.g., by nurseId or patientId) combined with appropriate indices, rather than fetching all rows and filtering them on the client.
