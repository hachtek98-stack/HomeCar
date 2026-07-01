## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-07-01 - [Optimizing Payload Size and OR Queries]
**Learning:** Shifting filtering to the backend reduces large payload sizes (like base64 images), but client-side filters must be retained if the backend query is a broader pre-filter to prevent regressions. Also, SQLite query planners use individual indices for each column more efficiently than a composite index when resolving OR conditions.
**Action:** Always create separate indices for columns involved in OR queries, and carefully match backend query breadth with client-side UI logic when optimizing.
