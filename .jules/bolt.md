## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-23 - [Massive API Payload Optimization]
**Learning:** Storing large base64 strings (like images) directly in a SQLite database table leads to massive, slow API responses if endpoints lack strict filtering, as the entire payload is fetched for irrelevant records.
**Action:** Always implement database-level strict filtering (e.g., by user role/ID) and appropriate indexing (e.g., individual indices on `status` and `nurseId` for `OR` queries) rather than fetching all records and filtering client-side.
