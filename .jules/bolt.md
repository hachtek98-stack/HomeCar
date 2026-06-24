## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-24 - [Database Query Filtering]
**Learning:** Fetching an entire table from SQLite and filtering on the frontend client creates massive API payloads when columns contain large base64 strings (like `prescriptionImage`).
**Action:** Always shift dataset filtering logic back to the database level (using indexed `WHERE` conditions) to minimize API payload size, memory load, and network bandwidth when large data objects are involved.
