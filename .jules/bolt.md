## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-23 - [Optimizing Payload Size with Backend Filtering]
**Learning:** The database schema stores large base64 strings (like `prescriptionImage`) directly in the `requests` table. Fetching all rows without backend filtering (even if filtered later on the client) leads to massive API payloads. Always use strict database-level filtering (e.g., by `nurseId` or `patientId`) and individual indices for `OR` conditions to optimize query execution and minimize payload size.
**Action:** When working with large datasets or heavy payload items like base64 strings, shift filtering logic from the client to the backend to minimize payload size and apply relevant database indices.
