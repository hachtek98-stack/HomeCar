## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-23 - [Database Payload Size Optimization]
**Learning:** Returning all rows with large base64 strings (`prescriptionImage`) to the client for frontend-filtering causes massive bandwidth issues.
**Action:** Shift filtering logic to the backend to restrict data early. Use `status = 'paid' OR nurseId = ?` for nurses and add individual database indices (`idx_requests_status`, `idx_requests_nurseId`) to allow the SQLite query planner to optimize the `OR` conditions efficiently.
