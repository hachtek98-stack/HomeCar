## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-05 - [Strict Database Filtering for Base64 Fields]
**Learning:** The database schema stores large base64 strings (`prescriptionImage`) directly in the `requests` table. Fetching all rows and filtering on the client causes massive API payloads and severe performance bottlenecks.
**Action:** Always use strict database-level filtering (e.g., by `nurseId` or `patientId`) combined with appropriate indices, rather than client-side filtering.
