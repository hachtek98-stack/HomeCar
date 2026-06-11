## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-24 - [Database Filtering and SQLite Indices for Large Payloads]
**Learning:** The database schema stores large base64 strings (like `prescriptionImage`) directly in the `requests` table. Fetching all rows without filtering on the backend causes massive API payloads that slow down the app, and queries with `OR` conditions require individual indices on each column to be optimized efficiently by SQLite.
**Action:** Always use strict database-level filtering combined with appropriate individual indices (not composite indices) for `OR` queries, rather than fetching all data and filtering it on the client.
