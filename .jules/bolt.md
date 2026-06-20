## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-20 - [SQLite OR Condition Optimization]
**Learning:** When optimizing SQLite database queries with `OR` conditions (e.g., `status = 'paid' OR nurseId = ?`), creating individual indices for each column is required rather than a single composite index to ensure the query planner can utilize them efficiently.
**Action:** Always create separate indices for columns used in `OR` clauses to prevent full table scans on large datasets.
