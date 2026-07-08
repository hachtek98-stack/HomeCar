## 2026-05-23 - [FlatList Performance Optimization]
**Learning:** In React Native, inline array operations (like `.filter()`) passed to a `FlatList`'s `data` prop break reference equality and internal `PureComponent` optimizations, causing unnecessary re-renders.
**Action:** Always wrap derived lists in a `useMemo` hook, `renderItem` functions in `useCallback`, and extract stateless utility functions outside the component scope.

## 2026-05-24 - [Backend Payload Optimization]
**Learning:** Sending the entire database payload (including large base64 images) to clients and filtering locally creates a severe memory and bandwidth bottleneck, particularly for nurses downloading irrelevant requests.
**Action:** Always pre-filter large datasets on the backend using targeted SQL constraints (e.g., `status = 'paid' OR nurseId = ?`) before sending them to the client to drastically reduce payload size and memory usage.
