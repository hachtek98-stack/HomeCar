## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-06-02 - [Server-Side Payload Filtering & DB Indexes for Base64 Images]
**Learning:** In applications storing large strings (like base64 images) in the database, relying solely on client-side filtering leads to massive network payloads and slow loading times. Additionally, without indexes on filtered columns, queries result in slow O(N) full table scans.
**Action:** Always implement strict database-level filtering via query parameters (e.g. `nurseId`) combined with appropriate DB indexes (e.g., `CREATE INDEX`) rather than fetching all rows and filtering them on the frontend.
