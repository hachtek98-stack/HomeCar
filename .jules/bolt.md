## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2024-10-25 - [Server-Side Filtering for Base64 Payloads]
**Learning:** Because this application's architecture embeds large base64 strings (`prescriptionImage`) directly into the `requests` table rows, fetching unfiltered lists causes severe network and memory bottlenecks.
**Action:** Always pre-filter data on the backend (e.g., `WHERE r.status = 'paid' OR r.nurseId = ?`) before sending to the client, especially when rows contain embedded media.
