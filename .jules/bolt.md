## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-27 - [Database Filtering for Large Payloads]
**Learning:** The database schema stores large base64 strings (like prescriptionImage) directly in the requests table. Fetching all rows and filtering them on the client causes massive API payloads.
**Action:** Always use strict database-level filtering combined with appropriate indices, rather than fetching all rows and filtering them on the client. When optimizing SQLite database queries with OR conditions, create individual indices for each column rather than a single composite index.
