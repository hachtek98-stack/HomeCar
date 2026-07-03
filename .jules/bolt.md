## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2025-05-23 - [Base64 Payload Optimization]
**Learning:** In this architecture, large base64 strings (`prescriptionImage`) are stored directly in the `requests` table. Fetching all requests without backend filtering causes the payload size to scale linearly with the total database size, creating severe bandwidth bottlenecks.
**Action:** When a table contains inline base64 images, always enforce strict database-level filtering (e.g., by user ID or status) to prevent sending unnecessary large payloads to the client.
