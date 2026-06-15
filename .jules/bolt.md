## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-24 - [Database Filter Performance and Large Payloads]
**Learning:** The database schema stores large base64 strings (`prescriptionImage`) directly in the `requests` table. Fetching all rows without strict database-level filtering creates massive API payloads and severe performance issues. Additionally, optimizing queries with `OR` conditions requires individual indices for each column instead of a single composite index for the query planner to utilize them efficiently.
**Action:** Always implement strict database-level filtering (e.g., by `nurseId` or `patientId`) for tables with large payload columns. Create individual indices for each column used in `OR` conditions.
